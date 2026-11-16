# Prototype findings

Part of the [HTTP server research](Home). The two earlier pages, [HTTP serving architecture](HTTP-serving-architecture) and [Reverse proxy: Caddy and NGINX](Reverse-proxy-Caddy-and-NGINX), compared the designs on a standalone Core dev instance with the proxies reaching Core over loopback TCP. This page records what came out of building the plugin for real: both proxy variants wired through Supervisor and Core, running on a Supervised installation, with Core reached over the Supervisor Unix socket, and measured both on the machine and from a laptop over Wi-Fi.

The prototype answers the first open question of the proxy page: the proxied numbers over the real Unix socket on a real installation. It does not yet include static asset offload or `X-Accel-Redirect` downloads; every request below goes through to Core.

## What was built

Two variants of the same plugin, so that the comparison is made on the real wiring rather than on standalone containers. Both share the Supervisor plumbing and the frontend changes; only the proxy program, how Core configures it and how certificates reach it differ.

| | Caddy variant | NGINX variant |
|---|---|---|
| Branches | `proxy-caddy` ([plugin](https://github.com/agners/plugin-proxy/tree/proxy-caddy)), `proxy-caddy-supervisor`, `proxy-caddy-core`, `proxy-frontend` | `proxy-nginx` ([plugin](https://github.com/agners/plugin-proxy/tree/proxy-nginx)), `proxy-nginx-supervisor`, `proxy-nginx-core`, same frontend branch |
| Proxy version | Caddy 2.11.7 | nginx 1.30.6 |
| Container | Host network, owns the HTTP and HTTPS ports Core used to own | Same |
| Core upstream | HTTP/1.1 over `/run/supervisor/core/plugins/proxy/core.sock`, a socket private to the proxy, separate from the Supervisor-to-Core socket | Same |
| How Core configures it | Core renders the whole Caddy JSON config and pushes it over the admin API on a Unix socket mounted from Supervisor. The push is atomic and includes the admin listener itself, otherwise Caddy would fall back to its TCP admin endpoint. Caddy autosaves the config in `/data`, so it comes back after a restart or reboot without waiting for Core. | Core writes `core.conf`, `certificate.pem` and `key.pem` into the shared run directory and calls Supervisor `POST /proxy/reload`, which runs `nginx -t && nginx -s reload` inside the container. nginx only includes that directory, so it serves nothing until Core has pushed a config. |
| Certificate rotation | Config push, no restart | File rewrite plus reload |
| WebSocket over HTTP/2 and HTTP/3 | Yes, RFC 8441 extended CONNECT (`GODEBUG=http2xconnect=1`) | No, WebSockets fall back to HTTP/1.1 |
| Supervisor API | `POST /proxy/options {"enabled": bool}`, restart, stats; the usual plugin lifecycle | Same, plus `POST /proxy/reload`, allowed for the Core role |

Core side, shared by both: a `CertificateSource` setting (`files`, `uploaded`, `generated`) with a locally generated CA for the `generated` source, an `https_port` setting defaulting to 443, requests arriving over the plugin socket treated as trusted for forwarded headers with the socket as the trust anchor rather than a peer address, the client address forwarded through ingress, and a fallback: when the proxy cannot be reached after five config pushes, Core serves directly on its own port, with TLS if a certificate is selected. The frontend branch adds certificate sources and the proxy status to the HTTP server settings page.

### Things learned while wiring it up

- **Fallback must clean up after itself.** When Core falls back to serving directly, a stale nginx config left in the run directory made the next nginx start crash-loop on `bind() to 0.0.0.0:8123` while Core held the port. Core now removes its files when it falls back, and Supervisor clears the run directory when the plugin is disabled. The Caddy variant had the same problem in a different place: it resumed its autosaved config at start, so a Caddy that came back after Core had fallen back crash-looped on the bind just the same (found on 2026-11-16 in a Compose setup, see below). Core cannot clear that autosave because the admin socket is what is unreachable, so the fix is in two parts. The plugin now starts from the admin-only config and loads the autosave through the admin socket, so a failed bind leaves Caddy up with its admin socket. Core, while serving directly, polls that socket every 30 seconds and, once it answers, closes its own listener, pushes the configuration and moves to the plugin socket; if the push is rejected it binds its port again and keeps polling. Verified end to end: the returning proxy stayed up with a warning and Core handed the port over within one poll interval. The nginx variant needs the same Core-side polling once it is rebased; today it stays in direct mode until the next restart.
- **Reboot persistence differs.** Caddy restores its autosaved config at start and is serving before Core is up. nginx starts empty after a reboot, because the run directory is a tmpfs, and waits for Core's first push.
- **Disable removes the image.** Supervisor's disable path drops the plugin's image tag and version from `proxy.json`, and enable always pulls. That is right for production and awkward for development with local images.
- **HTTP/3 through nginx needs the authority forwarded as Host.** HTTP/3 requests carry `:authority` and no `Host`; without an explicit `proxy_set_header Host $host` Core saw an empty host and rejected the request.
- **Caddy's admin API must stay on the socket.** Every pushed config repeats the admin listener. The first prototype omitted it once and lost control of the proxy until restart.
- **nginx workers run as root** in the prototype to reach Core's private socket, which Core creates with restrictive permissions. A dedicated group would be the clean solution.
- **The `GODEBUG=http2xconnect=1` setting** is what makes WebSockets work over HTTP/2 and HTTP/3 in Caddy's Go runtime today; nginx has no RFC 8441 support, so the frontend's WebSocket always opens a separate HTTP/1.1 connection behind nginx.

### The SSL profile does not reach the proxy

Core's HTTP settings carry an `ssl_profile`, one of the versioned Mozilla server-side TLS profiles (`modern_v4`, `intermediate_v4`, `modern_v6`, `intermediate_v6`). Each fixes a minimum TLS version and, except modern v6 which is TLS 1.3 only, an OpenSSL cipher list. Core applies it when it builds its own server context, which the prototype still does on the direct-serving fallback. Neither proxy renderer reads it:

- The Caddy config pushes a `tls_connection_policies` entry that only selects the certificate by tag. Protocol versions and cipher suites are Caddy's defaults: TLS 1.2 and 1.3 with Caddy's curated suites.
- The nginx config hardcodes `ssl_protocols TLSv1.2 TLSv1.3;` and sets no `ssl_ciphers`, so the OpenSSL defaults of the nginx image apply.

Both land roughly at Mozilla intermediate. A user who selects a modern profile expecting TLS 1.3 only still gets TLS 1.2 offered behind the proxy, and the settings page shows a profile the proxy does not honor. The mapping needed:

| | Caddy | nginx |
|---|---|---|
| Minimum version | `protocol_min` in the connection policy, `tls1.2` or `tls1.3` | `ssl_protocols` from the profile's minimum |
| Cipher suites | `cipher_suites` in IANA names (`TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256`); the OpenSSL names in `SSL_CIPHER_LISTS` must be translated | `ssl_ciphers` with the OpenSSL string straight from `SSL_CIPHER_LISTS`, plus `ssl_prefer_server_ciphers on` for the v4 profiles as the Mozilla generator does |
| Modern v6 | `protocol_min: tls1.3`, no cipher list; Go does not allow configuring TLS 1.3 suites, which matches the profile | `ssl_protocols TLSv1.3;`, no `ssl_ciphers` |
| Gaps | Go implements none of the DHE suites and only some of the CBC suites in the v4 intermediate list, so those become silently unavailable. Caddy rejects unknown suite names, so the translation must drop them deliberately. | None, nginx speaks the same OpenSSL strings as Core |

nginx is the direct mapping. Caddy needs a translation table and documents a smaller suite set, which only matters for the legacy clients the intermediate v4 profile exists for. HTTP/3 adds a further caveat for both: QUIC is TLS 1.3 only, so an intermediate profile has no effect on the h3 listener.

## Measurements on the Supervised installation

Setup: Debian 13 Supervised installation on an 8 vCPU VM on a Ryzen 9 7950X, 28 GB of memory, Docker Engine 29.9.3, Core 2026.12.0.dev with the prototype branches, frontend from the prototype branch. Four setups were measured:

- **direct**: plugin disabled, Core serves plain HTTP on 8123.
- **direct TLS**: plugin disabled, Core terminates TLS itself with aiohttp on 8123.
- **caddy** and **nginx**: plugin enabled, plain HTTP on 8123 and HTTPS on 443, Core reached over the Unix socket.

The harness (`proxy-bench`) measures, per protocol (HTTP/1.1 plain, HTTP/1.1 TLS, HTTP/2, HTTP/3, the last two only through a proxy):

- first byte of `GET /` on a fresh connection, including the handshake;
- a cold frontend load, the index plus its eight referenced assets over six parallel fresh connections;
- `GET /api/` and `GET /api/states` round trips on a kept-alive, authenticated connection;
- WebSocket connect plus auth, `ping` and `get_states` round trips;
- throughput with `oha`, 50 connections for 10 seconds against `GET /api/` with a bearer token;
- the app load in headless Chromium, time to the `load` event and to the frontend reporting itself ready;
- container memory from `docker stats`.

Every latency row is the median of 10 runs. The box runs were taken on 2026-11-03 (unauthenticated rows) and 2026-11-11 (authenticated rows and throughput), the laptop runs on the same days over Wi-Fi from a Ryzen 7 PRO 5850U laptop on the same network. The Wi-Fi link was noticeably worse on 2026-11-11 than on 2026-11-03, see below, so laptop numbers compare only within a day.

### On the machine

Medians in milliseconds unless stated otherwise. `-` means the protocol does not exist for that setup.

| Measurement | direct | direct TLS | caddy | nginx |
|---|---|---|---|---|
| First byte, h1 | 0.82 | - | 1.39 | 1.14 |
| First byte, h1 TLS | - | 3.28 | 3.73 | 3.63 |
| First byte, h2 | - | - | 4.08 | 3.45 |
| First byte, h3 | - | - | 4.07 | 3.78 |
| Cold load, h1 | 10.2 | - | 14.1 | 12.6 |
| Cold load, h1 TLS | - | 17.3 | 19.4 | 16.3 |
| Cold load, h2 | - | - | 17.7 | 12.4 |
| Cold load, h3 | - | - | 22.9 | 20.6 |
| `GET /api/`, h1 | 0.17 | - | 0.35 | 0.33 |
| `GET /api/`, h1 TLS | - | 0.24 | 0.37 | 0.33 |
| `GET /api/`, h2 | - | - | 0.50 | 0.41 |
| `GET /api/`, h3 | - | - | 0.50 | 0.48 |
| `GET /api/states`, h1 | 0.38 | - | 0.59 | 0.65 |
| `GET /api/states`, h2 | - | - | 0.65 | 0.59 |
| WebSocket connect and auth, plain | 1.15 | - | 1.51 | 0.91 |
| WebSocket connect and auth, TLS | - | 2.31 | 2.25 | 2.13 |
| WebSocket ping, plain | 0.07 | - | 0.08 | 0.06 |
| WebSocket `get_states`, plain | 0.28 | - | 0.31 | 0.33 |
| WebSocket `get_states`, TLS | - | 0.29 | 0.32 | 0.34 |
| Throughput h1, requests per second | 6107 | - | 4687 | 4437 |
| Throughput h1 TLS, requests per second | - | 4957 | 4321 | 4412 |
| Throughput h2, requests per second | - | - | 4272 | 4335 |
| Browser app ready, http h1 | 179 | - | 167 | 173 |
| Browser app ready, https h1 | - | 188 | 167 | 180 |
| Browser app ready, https h2 | - | - | 156 | 164 |
| Browser app ready, https h3 | - | - | 180 | 164 |
| Proxy container memory, MiB | - | - | 41 | 17 |

Reading:

- **The proxy hop costs about 0.15 ms per API round trip** over the Unix socket, on top of Core's 0.17 ms. WebSocket round trips are unaffected: the ping stays at 0.06 to 0.08 ms and `get_states` within 0.05 ms of direct, because the proxy only forwards frames.
- **Throughput under 50 concurrent connections drops by about a quarter** through either proxy, from 6100 to 4300 to 4700 requests per second. The proxy hop and Core's forwarded middleware both contribute; on the standalone measurements the middleware was the larger part. For TLS the comparison flips: Core terminating TLS itself manages 4957, the proxies 4300 to 4400 with Core seeing plain HTTP, so on this box in-process TLS is not the bottleneck at this load. The standalone measurements showed the proxy winning on handshake-heavy traffic, which this test, with keep-alive connections, does not exercise.
- **Caddy and nginx are equal within noise** on every latency row. nginx has slightly lower connect and cold-load numbers on HTTP/2; Caddy wins the HTTP/2 browser load by 8 ms. None of these differences survived a rerun consistently.
- **Memory is the one steady difference**: Caddy 41 MiB against nginx 17 MiB after the run. On 2026-11-03 the Caddy container sat at 65 MiB.
- **Browser app-ready time is dominated by the frontend**, at 155 to 190 ms regardless of setup. HTTP/2 gives the best result through both proxies.

### From a laptop over Wi-Fi

Same four setups, measured from the laptop. The link added roughly 1 ms per round trip and far more variance; p99 under load reached hundreds of milliseconds.

| Measurement | direct | direct TLS | caddy | nginx |
|---|---|---|---|---|
| First byte, h1 | 8.3 | - | 10.1 | 9.1 |
| First byte, h1 TLS | - | 12.7 | 17.2 | 15.5 |
| First byte, h2 | - | - | 15.9 | 14.7 |
| First byte, h3 | - | - | 16.8 | 14.8 |
| Cold load, h1 | 45.6 | - | 55.5 | 49.4 |
| Cold load, h1 TLS | - | 112.2 | 109.0 | 111.4 |
| Cold load, h2 | - | - | 111.6 | 108.0 |
| Cold load, h3 | - | - | 48.8 | 100.7 |
| `GET /api/`, h1 | 1.33 | - | 1.21 | 1.47 |
| `GET /api/`, h1 TLS | - | 1.24 | 1.31 | 1.53 |
| `GET /api/`, h2 | - | - | 1.70 | 1.84 |
| `GET /api/`, h3 | - | - | 1.40 | 1.82 |
| `GET /api/states`, h1 | 2.39 | - | 2.76 | 2.52 |
| WebSocket connect and auth, plain | 5.3 | - | 7.5 | 6.3 |
| WebSocket connect and auth, TLS | - | 15.7 | 12.1 | 12.5 |
| WebSocket ping, plain | 1.15 | - | 1.10 | 1.10 |
| WebSocket ping, TLS | - | 1.08 | 1.17 | 1.44 |
| WebSocket `get_states`, TLS | - | 7.8 | 6.8 | 7.3 |
| Throughput h1, requests per second | 2488 | - | 2008 | 1781 |
| Throughput h1 TLS, requests per second | - | 2022 | 1952 | 1773 |
| Throughput h2, requests per second | - | - | 1770 | 1539 |
| Browser app ready, https h1 | - | 399 | 414 | 419 |
| Browser app ready, https h2 | - | - | 423 | 424 |
| Browser app ready, https h3 | - | - | 424 | 421 |

On 2026-11-03, with a better link, the same cold loads over TLS took about 35 ms in every setup and the browser app-ready over HTTPS 290 to 350 ms; the relative picture was the same.

Reading:

- **Over the network the proxies are indistinguishable from direct** on API and WebSocket round trips. The 0.15 ms hop disappears into a 1 ms link.
- **TLS WebSocket connect is faster through either proxy** than Core doing the handshake itself, 12 ms against 15.7 ms. This is the handshake cost moving off the event loop, the effect the standalone measurements predicted.
- **HTTP/3 through Caddy is the one clear win**: the cold load over h3 took 49 ms where every other TLS variant took 100 to 112 ms, and this reproduced on 2026-11-03 at a smaller scale, 28.6 ms against 33 to 35 ms. nginx's HTTP/3 did not show the gain on either day. The difference is most likely Caddy's 0-RTT and connection coalescing on fresh connections, which is what the cold load exercises, and it is worth a dedicated look before drawing conclusions.
- **Throughput from the laptop is limited by the link** at roughly 2000 requests per second, with the proxy order the same as on the box.

### Caveats

- Single machine, shared CPUs between Core, proxy and load generator on the box runs. Ratios are reliable, absolute numbers are not.
- One run of 10 repetitions per row. A first Caddy round, started 90 seconds after a Core image rebuild, came out three to four times slower on every row because Core was still loading integrations; it was discarded and rerun once Core had settled. Measure only against a settled Core.
- The Wi-Fi link differed between the two days. Laptop rows compare only within a day.
- The login flow (`/auth/login_flow`) is not measured yet; the harness supports it but needs a username and password rather than a token.
- No static asset offload and no `X-Accel-Redirect` yet, so the largest predicted win is not in these numbers.

## Without Supervisor: Docker Compose

The Core side switches to proxied mode on two environment variables, so the same two images run under Docker Compose on a Container install. [Running with Docker Compose](Running-with-Docker-Compose) has the recipe. Verified on 2026-11-16: Core pushed its config on first start, a proxy restart resumed the autosaved config before Core noticed, and starting Core with the proxy stopped fell back to direct serving. The returning-proxy crash loop described above showed up here first, and the fix was verified here with the patched Core files bind-mounted into the container.

## A public certificate next to the local one

Option B of [TLS certificate options](TLS-certificate-options) was wired into Core on 2026-11-16 against the test zone `ha.printk.io`: a wildcard certificate for `*.<instance-id>.<zone>` from Let's Encrypt over ACME, with the DNS-01 record published by the zone's challenge API on a request signed with the ACME account key. The instance ID is derived from that key, so nothing is registered and no private key leaves the instance. Opt-in only, through websocket commands; zone, challenge API and ACME directory are settings, staging is the default directory.

- **One HTTPS listener, two certificates.** Caddy selects by SNI: a connection policy matched on the wildcard name picks the public certificate, the policy without a match keeps the local CA certificate as the default. Verified with `openssl s_client`: the public name gets the Let's Encrypt staging chain, `homeassistant.local` and connections without SNI get the local CA certificate, HTTP/2 through Caddy with the public name. Because the local certificate stays the default, the public one can be pushed whether or not the name resolves on the LAN; the resolver test only decides which URL to show.
- **Issuance is fast and does not block anything.** Account registration, order, challenge and finalization took about ten seconds on staging. The blocking ACME library runs in the executor, the challenge is posted with aiohttp, and a failure backs off for six hours. A daily check renews once a third of the lifetime is left.
- **Caddy drops every websocket on a config reload by default.** Pushing a new certificate closed the frontend's websocket with code 1001, and so did every earlier certificate change. The `reverse_proxy` handler's `stream_close_delay` keeps hijacked streams open after a reload; with it set, a certificate push no longer disconnects anyone.
- **The resolver test matters.** On the development network the router answered NXDOMAIN for the private address while `1.1.1.1` returned it, which is the rebinding-protection case from the design page. The probe compares the instance's own name with the zone's API name and reports it as filtered. It tests the resolver inside the container, which Docker copies from the host; clients on the same network usually use the same router, but not always.
- **Keys live in the private store.** Account key, registration, certificate key and chain are in `.storage/http.public_certificate` with owner-only permissions, like the local CA. That makes them part of backups: a restored backup gives a second instance the same identity, which is a decision still to take.
- **Not done.** The direct-serving fallback has one TLS context and ignores the public certificate; Python's `sni_callback` could add it. Core's single internal URL does not learn the new name. Nothing points real users at the test zone.

## Static files served by the proxy

The static asset offload from [Reverse proxy: Caddy and NGINX](Reverse-proxy-Caddy-and-NGINX) is built, on 2026-11-17, along the generic line: Core renders a file server route for every registered cacheable static path that lies in a directory the proxy has mounted, and leaves the rest to itself.

- **Two directories reach the proxy.** Supervisor mounts the frontend package of the Core image through a Docker image mount, and the user's `www` folder through a read-only bind mount, both at the paths Core sees them. The Core image exposes the package at `/usr/share/hass_frontend` through a relative symlink, which an image mount follows where an absolute one fails, and names that path in the `io.hass.frontend` label. Supervisor passes the directories to Core in `SUPERVISOR_PROXY_PATHS`.
- **No verification in Core.** The mount is the Core image, so the files cannot differ from the running Core unless the proxy container predates a Core update. Supervisor recreates the proxy before Core starts whenever the proxy's image mount is not the Core image about to run.
- **What the routes carry.** Brotli and gzip sidecars by `Accept-Encoding`, Core's cache header, its security headers, and the allow-origin header for the configured CORS origins, which the Cast receiver needs. The index page, the service workers and everything else stay in Core. A path that gets registered later, as integration panels do, triggers one more config push.
- **Caddy needed two modules.** The trimmed build had no file server and no Brotli precompressed module; both are compiled in now.
- **Measured through the file server**, 50 connections on the machine: a 56 KB frontend chunk at 41k requests per second, a small `/local` file at 68k. The direct-serving comparison did not complete in the same run; the research page has Core at about 5k on a smaller chunk.

## Assessment

- **The proxied numbers over the real Supervisor socket match the standalone prediction.** A few percent on REST latency, nothing on the WebSocket, a quarter on raw throughput under heavy concurrency, which no home installation reaches.
- **On a home network the proxy is invisible** except where it helps: TLS handshakes and HTTP/3 cold loads.
- **Caddy against nginx remains a question of operation, not performance.** Caddy's atomic JSON push, autosaved config that survives reboots, certificate rotation without reload and RFC 8441 WebSockets over HTTP/2 and HTTP/3 are all features the prototype used. nginx costs 24 MiB less memory, and needed two fixes along the way that Caddy did not: forwarding the HTTP/3 authority and running as root for the socket. Both variants needed the stale-config and returning-proxy work. With certificate issuance in Core, as [TLS certificate options](TLS-certificate-options) argues, certificate handling is no longer an argument for either proxy; the configuration model and the WebSocket support are. The recommendation from the proxy page stands: Caddy for the plugin.
- **Core's fallback to direct serving is essential** and worked in the disable, re-enable and reboot scenarios tried once the stale-config cleanup was in place.

## Still open

- Measure the cold load with the static offload in place, and the dashboard with custom cards. Supervised installations on an engine before 28 get no frontend offload; the www folder still works there.
- Bulk downloads via `X-Accel-Redirect` and the upload spooling design.
- HTTP/3 cold load: confirm why Caddy's h3 is twice as fast as nginx's, and why the Chromium app-ready rows do not show it.
- Login flow measurement with a username and password.
- Port the returning-proxy handover to the nginx variant: Core's poll and push, with the reload API standing in for the admin socket.
- Serve the public certificate when Core serves directly too, and show its URL where Core shows the internal URL.
- Map the `ssl_profile` setting onto both proxies, see above. Until then the proxy offers TLS 1.2 regardless of the profile.
- Automatic renewal of generated certificates: a renewed certificate reaches the proxy only when Core pushes its configuration again.
- Dedicated socket group instead of root nginx workers.
- `ha proxy` commands in the CLI, the plugin's entry in `version.json`, and a landing page served by the proxy while Core starts.
- Port conflict validation when an app wants the HTTP or HTTPS port the plugin now owns.
- UDP receive buffer (`net.core.rmem_max`) tuning for HTTP/3 on Home Assistant OS.
