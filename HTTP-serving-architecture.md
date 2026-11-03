# HTTP serving architecture

Part of the [HTTP server research](Home) for phase 2, SSL/TLS through the UI and dual stack. This page looks at the wider space of ways to serve HTTP from a Python application before narrowing to the two designs under consideration, aiohttp dual stack and a reverse proxy, and compares those two with measurements. The companion page [Reverse proxy: Caddy and NGINX](Reverse-proxy-Caddy-and-NGINX) goes into the proxy design in depth.

Everything measured here was measured on one machine in one afternoon; see [Measurements](#measurements) for the setup and caveats.

## Requirements

- Serve plain HTTP and HTTPS at the same time, on separate ports.
- TLS configuration through the UI, with certificates replaceable without a Core restart. Phase 3 adds automatic local certificate provisioning, so certificate rotation will become routine.
- Keep the WebSocket API, ingress, webhooks, OAuth callbacks, camera streams and server-sent events working unchanged.
- Keep working behind a user-managed reverse proxy via `use_x_forwarded_for` and `trusted_proxies`.
- Work on every install type. Only Home Assistant OS and Supervised have Supervisor to manage a proxy plugin; Container and Core installs have Core alone.

## What Core's HTTP layer is today

Core is an aiohttp web application on a single asyncio event loop. The HTTP integration owns the server, middleware (auth, ban, CORS, forwarded headers, security filter, headers) and static file serving. Over 80 component files define `HomeAssistantView` subclasses, over 1200 touch aiohttp, and the frontend talks to Core over one long-lived WebSocket per tab. aiohttp uses C extensions for HTTP parsing and WebSocket framing; Core enables `aiohttp-fast-zlib` and `orjson`.

Under Supervisor, Core also opens a Unix socket for Supervisor-to-Core traffic. TLS is terminated in-process by Python's `ssl` module on the event loop thread.

## The option space

| Option | What it means | Verdict |
|---|---|---|
| A. aiohttp dual stack | Core opens a plain and a TLS listener itself. TLS is handled by Python's `ssl` module on the event loop. Certificate changes need the TLS site restarted or the SSL context swapped. | Candidate. Universal: works on every install type. |
| B. Reverse proxy plugin | Supervisor runs Caddy or NGINX; Core configures it and listens on a Unix socket behind it. The proxy terminates TLS, speaks HTTP/2 and HTTP/3 to browsers, and can serve static files and bulk downloads. | Candidate on Supervisor installs only. |
| C. Replace the server: ASGI | Run Core under Granian, uvicorn or hypercorn for a faster server and native HTTP/2. | Rejected. aiohttp's web layer is not ASGI and there is no adapter; it would be a rewrite of the HTTP, WebSocket and ingress layers. Measured ceiling for the gain: about 14 percent on REST state dumps and near zero on the WebSocket. |
| D. Replace the server: WSGI | Classic Python deployment behind NGINX or uWSGI. | Rejected. Synchronous; incompatible with the asyncio core. |
| E. Alternative backend protocols | FastCGI, SCGI, uwsgi protocol, gRPC or HTTP/2 cleartext between proxy and Core. | Rejected. None pass WebSocket upgrades and streaming through cleanly, and aiohttp has no HTTP/2 server. HTTP/1.1 over a Unix socket with keep-alive is the right transport for B. |
| F. Event loop swap | uvloop under aiohttp. | Orthogonal to the decision. Core removed uvloop deliberately (core PRs 25929 and 29835) because it broke `stream` and `shell_command` subprocess handling. Measured gain on trivial handlers was about 20 percent; on Core endpoints it would be a fraction of that. |

Options C through F were examined so that the decision between A and B is made knowing what else exists. The rest of this page compares A and B.

## Trade-offs between aiohttp dual stack and a reverse proxy

| Aspect | A. aiohttp dual stack | B. Reverse proxy plugin |
|---|---|---|
| Install coverage | All install types | Home Assistant OS and Supervised only; Container and Core installs still need A |
| Protocols to the browser | HTTP/1.1 only | HTTP/1.1, HTTP/2, HTTP/3 |
| TLS CPU cost | On the event loop thread. Measured: per-request TLS record handling costs about a third of trivial-endpoint throughput, and each handshake blocks the loop for roughly 0.4 ms. | On the proxy's own threads and cores. Core's loop sees plain HTTP. |
| Certificate rotation | Swap the SSL context or restart the TLS site | Push a new config to the proxy over its admin socket; Caddy reloads atomically |
| Static assets | Served by Core at about 5k requests per second per chunk | Served by the proxy at 35k to 68k requests per second per chunk, never touching Core |
| Bulk downloads and uploads | Streamed through the event loop | Can be offloaded via `X-Accel-Redirect` and request spooling |
| Extra per-request cost | None | Core's forwarded-header middleware, measured at about 15 µs per request. The proxy hop itself is a few percent. |
| Memory | None | NGINX about 22 MB idle, Caddy about 53 MB idle |
| Moving parts | One process | Second container, Unix socket wiring, version coupling for static assets, update ordering |
| Behind a user's own proxy | Already supported | Two proxies in a chain; the plugin must preserve the user's `X-Forwarded-For` chain |
| Ingress | Unchanged | Supervisor's ingress is itself an aiohttp proxy; the plugin sits in front of or beside it |

The structural point is that A is required regardless, because Container and Core installs have no Supervisor. B is additive: it moves TLS, HTTP/2 and static serving out of Core on the installs where a proxy can be managed. The decision is therefore less "A or B" than "A alone" versus "A as baseline plus B on Supervisor installs".

## Measurements

Taken on 2026-11-03 on an 8 vCPU VM on a Ryzen 9 7950X, Python 3.14, load generated with `oha` at 64 concurrent connections for 10 seconds after warm-up. Core was a fresh dev instance (2026.12.0.dev0) with `default_config` and the `demo` integration, 142 entities, a 73 KB `/api/states` payload. Proxies ran as Docker containers on the host network and reached Core over loopback TCP, because Core only opens its Unix socket under Supervisor. Load generator, Core and proxies shared the CPUs, so absolute numbers are lower than a dedicated setup would give; the ratios are what matter. Single runs, no variance.

### Server microbenchmarks, trivial handlers, one process

| Server | GET 10 KB, rps | POST echo 10 KB, rps |
|---|---|---|
| aiohttp, default loop | 41.5k | 33.6k |
| aiohttp, uvloop | 49.6k | 39.6k |
| uvicorn, httptools, uvloop | 47.2k | 41.9k |
| uvicorn, h11, uvloop | 19.3k | 15.7k |
| Granian ASGI, 1 worker, 1 runtime thread | 93.0k | 70.3k |
| aiohttp, TLS in-process, GET 10 KB | 31.8k | |

Granian's published ratios hold: about 2x uvicorn-httptools and aiohttp on uvloop, which are level with each other.

### Core endpoints, plain HTTP, direct

| Endpoint | rps | p50 | Per request | aiohttp's share |
|---|---|---|---|---|
| `GET /api/`, auth and middleware only | 15.5k | 4.1 ms | 65 µs | about 37 percent |
| `GET /api/states`, 73 KB JSON | 5.7k | 10.8 ms | 176 µs | about 14 percent |
| `GET /frontend_latest/<1.5 KB chunk>` | 5.3k | 11.7 ms | 190 µs | about 13 percent |
| WebSocket `get_states`, 8 connections | 2.9k msg/s | 2.7 ms | 348 µs | under 5 percent |
| WebSocket `get_config`, 8 connections | 43.6k msg/s | 0.18 ms | 23 µs | n/a, cached |

aiohttp's share is the trivial-handler cost (24 µs) divided by the per-request cost. It bounds what any faster server could recover: 14 percent on a state dump, negligible on the WebSocket.

### TLS: in-process versus proxy

Core on plain HTTP, Core terminating TLS itself, and Core on plain HTTP behind Caddy or NGINX terminating TLS. Certificates were ECDSA P-256, TLS 1.3. The no-keep-alive row opens a new connection per request and so measures handshake cost. The proxies used an upstream pool of 256 idle connections; NGINX ran one worker process.

| Path | `GET /api/` | `GET /api/states` | WebSocket `get_states`, 8 conns | `GET /api/`, new connection per request | Frontend chunk |
|---|---|---|---|---|---|
| Core, plain | 15.5k | 5.7k | 2.9k | 8.6k | 5.3k, by Core |
| Core, TLS in-process | 10.2k | 4.7k | 2.6k | 2.1k | 4.2k, by Core |
| Caddy TLS, Core plain | 11.1k | 3.9k | 1.8k | 7.1k | 53.7k, by Caddy |
| NGINX TLS, Core plain | 11.1k | 3.8k | 2.1k | 2.4k | 28.2k, by NGINX |

Reading the table:

- In-process TLS costs Core about a third of its trivial-endpoint throughput and about 0.37 ms of event loop time per handshake. A burst of new connections stalls everything else on the loop.
- Behind a proxy, Core's REST throughput ends up about the same as in-process TLS, but for a different reason: the proxy does the TLS work on other cores, and Core instead pays about 15 µs per request in its forwarded-header middleware. Sending the same forwarded headers directly to Core, without a proxy, reproduced the drop from 14.5k to 11.9k on `GET /api/`.
- Caddy handles handshakes about 3.4x faster than Core in-process, because it uses all cores. NGINX with one worker matches Core; more workers would scale it.
- The WebSocket rows are depressed for every TLS path by the Python client decrypting 73 KB messages on the same CPUs, so compare them with each other, not with the plain row. The proxies lose 20 to 30 percent against in-process TLS on large WebSocket messages, from the extra encrypt-and-copy hop.
- Static assets are the one large win: the proxy serves a chunk 5 to 13x faster than Core and takes the request off the event loop entirely.

### Proxy configuration pitfall

With the proxies' default upstream idle pool of 32 connections and 64 concurrent clients, both Caddy and NGINX churned upstream connections and Core throughput fell by 2 to 4x. The pool must exceed the expected concurrency or the proxy makes Core slower rather than faster.

## Assessment

- A faster Python server is not a lever. The measured ceiling of about 14 percent on REST and near zero on the WebSocket does not justify an ASGI port.
- The proxy's value is not request throughput. REST and WebSocket throughput through a proxy are the same as or slightly below in-process TLS. Its value is taking TLS handshakes and static assets off the event loop, HTTP/2 and HTTP/3 to the browser, and proxy-managed certificate reloads.
- aiohttp dual stack is required anyway for installs without Supervisor, and it is adequate for a home network: in-process TLS still serves 10k trivial requests per second and 4.7k state dumps per second on one core.
- Core's forwarded-header middleware is the largest avoidable per-request cost behind any proxy, including user-managed ones. It is worth optimizing regardless of the decision.
- Static offload is the single largest measured improvement, and it only exists with a proxy.

## Next steps

- Decide whether the proxy plugin is shipped on Supervisor installs on top of aiohttp dual stack, or whether dual stack alone is the phase 2 deliverable. The companion page covers the proxy design.
- Repeat the proxy measurements over the Supervisor Unix socket on a real Home Assistant OS install, adding a state subscription stream, a camera stream and a cold frontend load over HTTP/2.
- Profile and reduce the forwarded middleware cost in Core, and consider a cheaper path for requests arriving over the trusted plugin socket.
- Measure certificate rotation in both designs: how long the TLS listener is unavailable when the certificate changes.

## Sources

- [NGINX changelog](https://nginx.org/en/CHANGES)
- [ngx_http_proxy_module documentation](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
- [Caddy reverse_proxy directive](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy)
- [Granian benchmarks versus other servers](https://github.com/emmett-framework/granian/blob/master/benchmarks/vs.md)
- [HttpArena aiohttp entry](https://www.http-arena.com/frameworks/aiohttp/)
- [uvloop on aiohttp's parser bottleneck](https://magic.io/blog/uvloop-blazing-fast-python-networking/)
- [picows on PyPI](https://pypi.org/project/picows)
- [Benchmarking IP and Unix domain sockets for real](https://blog.myhro.info/2017/01/benchmarking-ip-and-unix-domain-sockets-for-real)
- [Unix socket versus TCP with keep-alive](https://samuel.dalesjo.net/2020/06/17/test-unix-socket/)
- [Ignore all web performance benchmarks](https://blog.miguelgrinberg.com/post/ignore-all-web-performance-benchmarks-including-this-one)
