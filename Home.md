# HTTP server research

Phase 1 of the HTTP server configuration work moved the port default and made the HTTP settings configurable through the UI. Phase 2 adds SSL/TLS configuration through the UI and dual stack: serving HTTP and HTTPS at the same time, so encrypted browser access does not break devices that can only speak plain HTTP. Phase 3 will add automatic local certificate provisioning on top.

The open decision for phase 2 is how dual stack is served. Two designs were in mind from the start: Core opens a plain and a TLS listener itself through aiohttp, or a reverse proxy such as Caddy or NGINX sits in front of Core and terminates TLS. Whatever is chosen must keep working for users who already run their own reverse proxy, and must work on every install type, including the ones without Supervisor.

Before zeroing in on those two, this research took a wider look at how a Python application can serve HTTP at all, so the decision is made against the alternatives rather than by habit. It then measured the candidates on a real Core instance rather than relying on published microbenchmarks alone. The proxy plugin in this repository is the prototype of the reverse proxy design.

## Pages

- [HTTP serving architecture](HTTP-serving-architecture). The headline page. Requirements, the full option space from ASGI and WSGI to alternative backend protocols, why those were set aside, and the trade-offs between aiohttp dual stack and a reverse proxy. Includes the measurements: server microbenchmarks, Core's own per-request cost, and TLS terminated in-process versus by a proxy.
- [Reverse proxy: Caddy and NGINX](Reverse-proxy-Caddy-and-NGINX). The companion page for the proxy design. Transport between proxy and Core, tuning that decides whether a proxy helps or hurts, a Caddy versus NGINX feature comparison, what the proxy can take off Core (TLS, static frontend assets, bulk downloads and uploads), how the frontend files reach the proxy container, and the proxied measurements.
- [Prototype findings](Prototype-findings). What came out of building the plugin: both a Caddy and an NGINX variant wired through Supervisor and Core, the lessons from the wiring, the measurements with static offload on a Proxmox VM and a Home Assistant Green (precache storms with a probe on Core's event loop, endpoint throughput, large downloads, browser loads, also from a laptop over Wi-Fi), the earlier latency round on a Supervised installation, and the same stack under Docker Compose.
- [Running with Docker Compose](Running-with-Docker-Compose). The recipe for running the Caddy plugin and the prototype Core without Supervisor: the Compose file, the shared sockets, first start, HTTPS with the generated and the public certificate, what was verified, and what Compose does not give.
- [TLS certificate options](TLS-certificate-options). Where the certificate comes from once HTTPS is served: a local CA, a publicly trusted certificate on a foundation-run domain, the user's own domain, and the alternatives that were set aside. Covers what each costs, what it means for the proxy choice, and what still has to be tested.

## Where things stand

- A faster Python server is not a lever: the measured ceiling is about 14 percent on REST state dumps and near zero on the WebSocket.
- aiohttp dual stack is needed regardless, since Container and Core installs have no Supervisor to run a plugin, and it is adequate for a home network.
- The proxy does not raise request throughput. It takes TLS handshakes and static assets off Core's event loop, adds HTTP/2 and HTTP/3 to the browser, and makes certificate rotation a config push instead of a listener restart.
- Static asset offload is the largest measured win, 5 to 13x per asset request, and exists only with a proxy. On Home Assistant OS the files reach the proxy through a Docker image mount of the Core image.
- Caddy is the recommended proxy for the plugin, for its atomic admin API and built-in certificate handling. NGINX remains a valid alternative where memory is the constraint.

The architecture and proxy pages measured on one machine in one afternoon, with proxies reaching Core over loopback TCP rather than the Supervisor Unix socket. The prototype page repeats the measurements on the real wiring: the proxy hop costs about 0.15 ms per REST round trip and nothing on the WebSocket, is invisible from a laptop over Wi-Fi, and Caddy's HTTP/3 halves the cold load over the network. 

With static offload in the plugin, the prototype page also has the numbers from real hardware. On a Home Assistant Green a frontend update served by Core keeps the event loop busy for 7 seconds per browser and 18 to 21 seconds with three; served by the plugin it takes a second and Core does not notice it. A proxy that only passes requests through is worse than no proxy for static files. Core's own TLS is weak on new connections, on the WebSocket under load and, through an asyncio fallback, on file downloads at 14 MB/s.
