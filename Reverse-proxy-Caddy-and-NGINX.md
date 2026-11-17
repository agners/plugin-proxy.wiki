# Reverse proxy: Caddy and NGINX

Part of the [HTTP server research](Home) and companion to [HTTP serving architecture](HTTP-serving-architecture). That page compares aiohttp dual stack against a reverse proxy in front of Core. This page assumes a proxy is in play and looks at how it should talk to Core, what Caddy and NGINX each offer, what work the proxy can take off Core, and what the measurements say about each.

## Transport between proxy and Core

| Transport | Verdict | Reason |
|---|---|---|
| HTTP/1.1 over Unix socket | **Chosen** | WebSocket upgrade, streaming and chunked bodies all work. Unix sockets measured 5 to 10 percent more throughput than loopback TCP behind NGINX in the one real-workload test found. Core already opens a Unix socket under Supervisor. |
| HTTP/1.1 over loopback TCP | Fallback | Slightly slower and exposes a port Core must protect. Used for the measurements on this page because Core only opens its Unix socket under Supervisor. |
| FastCGI, SCGI | Rejected | NGINX cannot pass WebSocket upgrades through them. Streaming responses are awkward. Python implementations are synchronous and unmaintained. |
| uwsgi protocol | Rejected | WSGI-shaped, no WebSocket passthrough. |
| HTTP/2 cleartext to Core | Not usable | NGINX 1.29.4 and Caddy both support HTTP/2 upstreams, but aiohttp has no HTTP/2 server. Keep-alive pooling gives most of the multiplexing benefit anyway. |
| HTTP/3 to Core | Not usable | Caddy has experimental support. Nothing on the Python side. |
| gRPC | Rejected | Different API. The frontend speaks JSON over WebSocket. |

### Tuning that matters

- **Upstream keep-alive pool larger than the expected concurrency.** Without keep-alive the proxy opens a new upstream connection per request, which is most of the per-request cost over a Unix socket. Worse, a pool smaller than the concurrency churns connections: measured with the default idle pool of 32 and 64 concurrent clients, Core throughput fell 2 to 4x behind both proxies. Caddy: `keepalive_idle_conns_per_host`. NGINX: `keepalive` in the upstream block, on by default only since 1.29.7.
- **No response buffering on streaming paths.** Camera MJPEG, server-sent events and the WebSocket need immediate flushing. Caddy: `flush_interval -1`. NGINX: `proxy_buffering off`.
- **Long read timeouts.** Idle WebSocket sessions must not be dropped by the proxy. Caddy's default has no stream timeout. NGINX needs `proxy_read_timeout` raised.
- **Client address.** aiohttp does not speak the PROXY protocol. The proxy sets `X-Forwarded-For` and Core trusts the local socket peer. A user's own proxy in front of the plugin must have its `X-Forwarded-For` chain preserved, so Core's `trusted_proxies` keeps working.
- **Forwarded-header cost in Core.** Core's forwarded middleware costs about 15 µs per request, measured by sending the headers directly without a proxy. Over the trusted plugin socket Core could skip the parsing.

## Caddy versus NGINX

| Aspect | Caddy | NGINX |
|---|---|---|
| Unix socket upstream | `unix/` address form; WebSocket upgrade works | `unix:` in `proxy_pass` |
| Upstream keep-alive default | On, 32 idle per host | On since 1.29.7, manual before |
| HTTP/2 and HTTP/3 to browser | Both | Both |
| HTTP/2 to upstream | Yes, including h2c | Since 1.29.4 |
| Certificate handling | Built in, automatic, atomic reload through the admin API | External tooling, signal-based reload of config files |
| Runtime configuration | JSON admin API over a Unix socket; Core can push the whole config atomically | Config files plus reload; Core writes files and asks Supervisor to reload |
| Static files with precompressed sidecars | `file_server` with `precompressed br gzip` | `gzip_static`; brotli needs a module |
| Backend-triggered file serving | `intercept` or `handle_response` matching `X-Accel-Redirect`, then `rewrite` and `file_server`. Documented pattern, not a dedicated directive. | Native `X-Accel-Redirect`, plus `X-Accel-Buffering`, `X-Accel-Expires`, `X-Accel-Limit-Rate` |
| Threading | Go runtime, all cores | Worker processes, one core each |
| Idle memory | About 53 MB | About 22 MB |
| Memory at 10k connections | About 58 MB | About 32 MB |
| Published proxy throughput | Roughly 5 to 15 percent below NGINX in most tests, ahead in some TLS tests | Baseline |

Published throughput differences are within noise for a home network. The consistent differences are memory, where Caddy's Go runtime costs about 30 MB extra, and configuration, where Caddy's admin API lets Core own the proxy without file templating or restarts.

## What the proxy can take off Core

### TLS termination

Core terminating TLS itself does the handshake and record processing on the event loop thread. Measured: in-process TLS cuts Core's trivial-endpoint throughput by a third and each handshake takes about 0.37 ms of loop time. Behind a proxy, Core sees plain HTTP and the TLS work runs on the proxy's cores. Caddy handled handshakes 3.4x faster than Core in-process; NGINX with one worker matched Core and scales with more workers.

### Static frontend assets

What the frontend package contains, as served by Core today:

| Path | Content | Caching |
|---|---|---|
| `/frontend_latest`, `/frontend_es5` | About 4800 content-hashed chunks, 269 MB including sidecars | Immutable |
| `/static` | Icons, fonts, images | Immutable |
| Service workers, `robots.txt`, `onboarding.html`, `/auth/authorize` | Fixed files | No cache |
| `/local` | User `www` directory under `/config` | Cacheable |
| `/` and every panel route | Jinja-rendered index with extra module URLs and onboarding redirect | Dynamic, stays in Core |

Nearly every file ships with `.br` and `.gz` sidecars, so the proxy serves them without recompressing. The proxy routes these paths to its file server ahead of the reverse proxy route, so Core never sees the requests. `X-Accel-Redirect` is the wrong tool for this: its point is that Core never handles the request at all. In frontend development mode with a repository path, everything stays in Core.

Measured on a 1.5 KB chunk: Core serves about 5k requests per second, Caddy's file server 35k to 54k, NGINX 28k to 68k. aiohttp's static path runs Core's full middleware chain and an executor stat per request. In steady state the service worker caches the chunks, so the offload helps first load, reloads after an update, and clients without a service worker. HTTP/2 to the browser helps the cold-load chunk graph regardless of who serves the files.

#### Getting the files into the proxy container

The frontend lives inside the Core image as a Python package. Options considered:

| Option | How | Pros | Cons |
|---|---|---|---|
| Docker image mount | Supervisor mounts the Core image's `hass_frontend` directory read-only into the proxy with `type=image,image-subpath=...` | No copy, atomic with the Core image | Needs Docker Engine 28.0 or newer. Proxy must be recreated on every Core update. |
| Supervisor extracts from the image | On Core update, Supervisor copies the directory out of the image into the proxy's data directory | Works on any Docker, works while Core is down | 269 MB copy per update on the data partition |
| Core copies at startup | Shared directory mounted read-write into Core, read-only into the proxy; Core syncs when a version marker differs | Simplest wiring | Core startup does a 269 MB copy once per update, slow on SD cards |
| Separate frontend artifact | Supervisor fetches a frontend tarball matching Core's pinned version | Clean separation | Second release pipeline and a version contract that does not exist today |

**Decision:** Home Assistant OS uses the Docker image mount. HAOS controls the Docker Engine version, so the 28.0 requirement is a given there. Supervised installations on older engines would need the extraction fallback or no static offload at all. Either way there is a version skew window around Core updates. The guard is to mount the same directory read-only into Core as well, so Core can compare it with its own package and only push the static routes when they match; otherwise Core keeps serving the assets itself. The subpath inside the image depends on the Python version, so it should come from an image label or from Core rather than be hardcoded.

### Bulk downloads and uploads

- **Backup and media downloads.** Core authenticates and responds with `X-Accel-Redirect`; the proxy streams the file from a private root. This removes multi-gigabyte transfers from the event loop. NGINX has this natively. Caddy implements it with `intercept`, `rewrite` and `file_server`; the documented example uses exactly this header, and the private root is implicitly internal.
- **Backup uploads.** The proxy can spool the request body to disk and hand Core a path instead of streaming chunks through aiohttp. Not yet designed.

## Measurements

Setup as described on the architecture page: 8 vCPU VM, Core dev instance with `demo`, 142 entities, `oha` at 64 connections, proxies in Docker on the host network reaching Core over loopback TCP, upstream pools of 256, NGINX with one worker. Single runs, shared CPUs, so ratios matter more than absolute numbers.

### Plain HTTP: direct versus proxied

| Path | Direct | Via Caddy | Via NGINX |
|---|---|---|---|
| `GET /api/` | 15.5k | 11.3k | 11.7k |
| `GET /api/states` | 5.7k | 4.4k | 4.7k |
| WebSocket `get_states`, 8 connections | 2.9k | 2.8k | 2.7k |
| WebSocket `get_states`, 64 connections | 2.4k | 2.3k | 2.3k |
| Frontend chunk, served by Core | 5.3k | 4.3k | n/a |
| Frontend chunk, served by proxy | n/a | 34.9k | 68.1k |

The REST drop is almost entirely Core's forwarded middleware, not the proxy hop: sending the same headers directly to Core dropped `GET /api/` from 14.5k to 11.9k. After subtracting that, each proxy costs a few percent on REST and 3 to 7 percent on the WebSocket. Caddy and NGINX are within noise of each other on proxied traffic. NGINX serves static files about twice as fast as Caddy here, though both are far beyond anything a home network needs.

### TLS terminated by the proxy

| Path | Core TLS in-process | Caddy TLS, Core plain | NGINX TLS, Core plain |
|---|---|---|---|
| `GET /api/` | 10.2k | 11.1k | 11.1k |
| `GET /api/states` | 4.7k | 3.9k | 3.8k |
| WebSocket `get_states`, 8 connections | 2.6k | 1.8k | 2.1k |
| `GET /api/`, new connection per request | 2.1k | 7.1k | 2.4k |
| Frontend chunk | 4.2k, by Core | 53.7k, by Caddy | 28.2k, by NGINX |

Handshakes are where the proxy wins, by freeing the event loop and using more cores. Large WebSocket messages lose 20 to 30 percent to the extra encrypt-and-copy hop; all TLS WebSocket rows are also depressed by the Python client decrypting on the same CPUs.

## Assessment

- Choose Caddy for the plugin. The atomic admin API and built-in certificate handling fit a design where Core owns the proxy configuration, and phase 3's automatic certificate provisioning builds on the same machinery. The costs are about 30 MB of memory and an `X-Accel-Redirect` pattern assembled from generic pieces.
- NGINX remains a valid alternative where memory is the constraint. Its static serving and bulk download support are native and faster, and it is what existing NGINX Proxy Manager users already run.
- Size the upstream pool above the expected concurrency, disable buffering on streaming paths, and keep read timeouts long. These three settings decide whether the proxy helps or hurts.
- Offload static assets via the image mount and bulk downloads via `X-Accel-Redirect`. These are the largest measured wins and the only ones that remove work from Core rather than moving it.
- Reduce the forwarded middleware cost in Core for requests arriving over the plugin socket.

## Open questions

- Repeat the proxied measurements over the Supervisor Unix socket on a real Home Assistant OS install. [Prototype findings](Prototype-findings) has them for the plugin on a Home Assistant Green, with static offload, started by hand next to the regular installation rather than managed by Supervisor.
- Whether Supervised installations get the extraction fallback for static assets or skip the offload.
- Update ordering: Supervisor must recreate the proxy with the new image mount before Core pushes static routes, or rely on Core's verification mount to degrade gracefully.
- Design of the upload spooling path for backups.
- How the plugin coexists with Supervisor's ingress proxy and with a user's own reverse proxy in front.

## Sources

- [Caddy reverse_proxy directive](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy)
- [Caddy intercept directive](https://caddyserver.com/docs/caddyfile/directives/intercept)
- [X-Accel-Redirect with Caddy 2.10](https://caddy.community/t/using-x-accel-redirect-and-intercept-in-2-10-2/33449)
- [Caddy issue #7656, WebSocket over Unix socket](https://github.com/caddyserver/caddy/issues/7656)
- [NGINX changelog](https://nginx.org/en/CHANGES)
- [ngx_http_proxy_module documentation](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
- [NGINX upstream keepalive guide](https://www.netdata.cloud/guides/nginx/nginx-upstream-keepalive/)
- [Reverse proxy benchmark: NGINX, Caddy, Traefik, HAProxy](https://github.com/fabianwimberger/reverse-proxy-benchmark)
- [Nginx vs Caddy in 2026](https://privatedevops.com/articles/nginx-vs-caddy-2026-reverse-proxy-comparison)
- [Caddy vs Nginx head-to-head](https://www.techplained.com/caddy-vs-nginx)
- [Docker image mounts](https://docs.docker.com/engine/storage/image-mounts/)
- [Handling large file downloads with NGINX](https://reintech.io/blog/handling-large-file-downloads-with-nginx)
- [Benchmarking IP and Unix domain sockets for real](https://blog.myhro.info/2017/01/benchmarking-ip-and-unix-domain-sockets-for-real)
