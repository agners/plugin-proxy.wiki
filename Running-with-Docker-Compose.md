# Running with Docker Compose

The proxy plugin and the Core branch that drives it run without Supervisor. This page is the recipe used on 2026-11-16 to test the Caddy variant, the direct-serving fallback, and the public certificate on a Container-style install. It is a test setup, not a supported one; the paths and variable names still say Supervisor and are discussed at the end.

## How it fits together

Core switches to proxied mode on two environment variables: the path of the proxy's admin socket and the path of the socket Core listens on for the proxy. Both containers share the host network. The proxy owns the HTTP and HTTPS ports and forwards to Core's Unix socket. Core never opens a TCP port while the proxy is reachable, and falls back to its own port when it is not, then hands the ports back once the proxy answers again.

Three directories are shared through bind mounts:

| Mount | In the proxy | In Core | Holds |
|---|---|---|---|
| `./proxy-data` | `/data` | | Caddy's autosaved config, so a proxy restart resumes it without Core |
| `./run/proxy` | `/run/supervisor/proxy` | `/run/supervisor/proxy` | The admin socket, created by Caddy with mode 0600 |
| `./run/core-proxy` | `/run/supervisor/core/plugins/proxy`, read-only | `/run/supervisor/core/plugins/proxy` | The socket Core listens on, created by Core |
| Core image, `usr/share/hass_frontend` | `/usr/share/hass_frontend`, read-only | | The frontend package, through a Docker image mount (Engine 28 or newer) |
| `./config/www` | `/config/www`, read-only | `/config/www`, as part of `/config` | The user's static files, served as `/local` |

The last two let the proxy serve static files itself. Core learns which directories the proxy sees at the same path from `SUPERVISOR_PROXY_PATHS`, and pushes file server routes for the cacheable static paths inside them, see [Prototype findings](Prototype-findings).

The paths inside the containers are fixed: Core renders them into the Caddy config, so the mounts have to land exactly there.

## The Compose file

```yaml
services:
  proxy:
    image: ghcr.io/agners/amd64-hassio-proxy:2026.11.0-caddy
    network_mode: host
    restart: unless-stopped
    volumes:
      - ./proxy-data:/data
      - ./run/proxy:/run/supervisor/proxy
      - ./run/core-proxy:/run/supervisor/core/plugins/proxy:ro
      - type: image
        source: ghcr.io/agners/qemux86-64-homeassistant:2026.12.0.dev202611050216-caddy-public
        target: /usr/share/hass_frontend
        read_only: true
        image:
          subpath: usr/share/hass_frontend
      - ./config/www:/config/www:ro

  homeassistant:
    image: ghcr.io/agners/qemux86-64-homeassistant:2026.12.0.dev202611050216-caddy-public
    network_mode: host
    restart: unless-stopped
    depends_on:
      - proxy
    environment:
      SUPERVISOR_PROXY_SOCKET: /run/supervisor/proxy/proxy.sock
      SUPERVISOR_PROXY_CORE_SOCKET: /run/supervisor/core/plugins/proxy/core.sock
      SUPERVISOR_PROXY_PATHS: /usr/share/hass_frontend:/config/www
    volumes:
      - ./config:/config
      - ./run/proxy:/run/supervisor/proxy
      - ./run/core-proxy:/run/supervisor/core/plugins/proxy
      - /etc/localtime:/etc/localtime:ro
```

Both images are prototype builds for amd64, published under `ghcr.io/agners`: the plugin from the `proxy-caddy` branch of this repository, built with `--label io.hass.version=2026.11.0`, and Core from the `proxy-caddy-core` branch of the Core fork with the `proxy-frontend` branch of the frontend fork as its wheel. Other architectures have to be built from those branches.

`restart: unless-stopped` stands in for Supervisor's watchdog. The proxy must not crash-loop when Core holds the ports; see the returning-proxy fix on [Prototype findings](Prototype-findings).

## First start

1. `docker compose up -d`. Docker creates the mounted directories next to the Compose file on the first start, owned by root; create `config` yourself first if you want to edit its files as your own user. Core writes it as root either way. Core comes up on port 80 behind Caddy, since the default HTTP server port for a proxied install is 80. On the first start Core pushes its config to the proxy, and every request carries `Via: 1.1 Caddy`.
2. Open `http://<address>/` and finish onboarding, or do it over the REST onboarding API.

To tell the two modes apart: `ss -ltn` in the Core container shows no TCP listener while the proxy serves; a `Via` header in any response means the request went through Caddy.

Ports other than 80 and 443 are a storage edit, not YAML: an `http:` block in `configuration.yaml` becomes a pending configuration that Core reverts after five minutes when nobody promotes it. Set `server_port` and `https_port` in the `stable` slot of `config/.storage/http` while Core is stopped. The ports must differ.

## HTTPS

HTTPS needs a certificate selected in the HTTP settings. In the UI it is Settings, System, Network, the HTTP server card, SSL section. For a scripted start, set `"certificate": "generated"` in the stable slot of `config/.storage/http`; Core then issues a certificate from its own CA on start. Caddy serves HTTPS on the HTTPS port, 443 by default, next to HTTP. The API keeps pointing at the plain port, so devices without TLS keep working.

The selected certificate is the default for every connection. A connection by IP address or `homeassistant.local` gets it, and the browser warns until the CA certificate from the same section is installed on the device.

## The public certificate

With the proxy available the SSL section also offers a certificate from a public certificate authority for a name under a shared zone, as described in [TLS certificate options](TLS-certificate-options), option B. The test zone is `ha.printk.io`. Clicking "Get certificate" takes about ten seconds against Let's Encrypt staging. Afterwards:

- The section shows the name to reach the instance under, `https://<ip-with-dashes>.<instance-id>.ha.printk.io`, and whether the local resolver returns the address for it. A router with DNS rebinding protection does not; adding `ha.printk.io` to its exception list fixed it on the test network.
- Caddy serves the public certificate for that name only, by SNI, and the selected certificate for everything else. Both live on the same HTTPS listener.
- The certificate survives restarts and renews on its own once a third of its lifetime is left. The account key, which is the instance's identity, is in `config/.storage/http.public_certificate`.
- The "Test certificate" switch selects staging, which browsers do not trust. Switching it off and renewing gets a trusted one from production, at the cost of one of the zone's 50 certificates per week.

The same can be driven over the websocket API with `http/public_certificate/status`, `enable` with optional `zone`, `api_url` and `directory_url`, and `disable`.

## What was verified here

- A fresh start serves through Caddy. A proxy restart alone resumes the autosaved config over the admin API before Core notices.
- With the proxy stopped, Core falls back to serving directly after five push attempts. Starting the proxy again leaves it running with a warning, and Core hands the ports over within the 30 second poll, with no container restarts.
- A certificate change reloads Caddy without dropping open websockets, after the stream close delay was added to the reverse proxy handler.
- SNI selects the certificate: the public name gets the Let's Encrypt chain, `homeassistant.local` and connections without SNI get the local CA certificate. HTTP/2 works through Caddy by the public name.

## What Compose does not give

- Nobody recreates the proxy container on a Core update. The image mount names the Core image, so after pulling a new Core image the proxy has to be recreated with `docker compose up -d --force-recreate`, which Supervisor does on its own.
- The directory paths and the variable names say Supervisor although no Supervisor is involved. Before this becomes a supported setup they should be renamed, and the paths made configurable.
- No landing page while Core starts, no port conflict checks against other containers, no watchdog beyond the restart policy.
