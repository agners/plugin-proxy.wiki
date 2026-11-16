# TLS certificate options

Back to [Home](Home).

Serving HTTPS is only half of the problem. The other half is where the certificate comes from, and whether browsers and the companion apps trust it without the user doing anything. This page lists the options for a Home Assistant instance that runs on a local network, what each one costs, and what still has to be tested. It is input for phase 3 (automatic local certificate provisioning) and for the question of whether HTTPS can ever be on by default.

Status as of November 2026. Nothing on this page has been decided.

## Summary

- Only a publicly trusted certificate on a foundation-run domain gives trusted HTTPS with no user action. It fails behind routers with DNS rebinding protection and whenever the internet is down.
- A local certificate authority works offline, but every client device has to install the root once.
- "TLS by default" therefore has to be layered: a public certificate where it works, a local CA as the fallback, and plain HTTP kept alive in both cases.
- Certificate issuance belongs in Core, not in the proxy. That makes it work on install types without Supervisor and removes certificate handling as an argument for one proxy over the other.

## Constraints

- **No public certificate for `.local` names or private IP addresses.** Public CAs only issue for names and addresses they can validate from the internet. Let's Encrypt IP address certificates (generally available since January 2026, 160-hour lifetime) do not cover LAN addresses.
- **Passkeys need a real domain.** WebAuthn does not accept an IP address as relying party ID, and Chrome reportedly rejects `.local` as well (one report, to be confirmed). A local CA on `homeassistant.local` gives a secure context but probably not passkeys.
- **Browsers are not forcing the issue.** Chrome 154 enables HTTPS by default for public sites only. Plain HTTP on private addresses keeps working without a warning.
- **Certificate lifetimes are shrinking.** Let's Encrypt's default lifetime drops to 64 days in February 2027 and to 45 days in February 2028. An instance has to reach the internet about once a month to keep a public certificate valid.
- **Devices need plain HTTP.** Cameras, ESP8266 hardware, Cast targets and media players either cannot do TLS or will not trust a private CA. Dual stack stays mandatory whatever the certificate source is.
- **Local first.** Losing the internet connection must not lock users out of their own instance.

## Options

| Option | Trusted without user action | Works offline | Passkeys | Main problem |
|---|---|---|---|---|
| A. Local CA | No, root install per device | Yes | Unlikely on `.local` | Trust install UX and support load |
| B. Foundation domain with IP-encoded names | Yes | No | Yes | DNS rebinding protection, internet dependency |
| C. The user's own domain through ACME | Yes | Only with local DNS | Yes | Only for users who own a domain |
| D. Pinning in the companion apps | Apps only | Yes | No | Does nothing for browsers |
| E. Frontend on a public origin plus Local Network Access | Chrome and Firefox only | No | Not for the local instance | No signal from Safari, frontend no longer served locally |
| F. IETF SETTLE | Future | Yes | Unknown | Not standardized, no browser support |

### A. Local CA

Core generates a root certificate and issues a leaf for the instance's names and addresses. The user downloads the root and installs it on each client device.

- This is what the prototype implements. Core creates the CA and the leaf with the `cryptography` library and hands them to whatever terminates TLS: Caddy, NGINX, or aiohttp itself.
- Works without internet and without any foundation-run service.
- The leaf can be reissued when the hostname or IP address changes, without the user having to trust anything again.
- The Android companion app already trusts user-installed CAs (its network security config lists the user store). The iOS app has code to store trust exceptions for servers the system does not trust; the flow has not been tested here.
- Wear OS cannot install user certificates.
- Firefox keeps its own trust store, so the root has to be imported there separately.
- A root that a user has trusted can sign for any name. Name constraints would limit that to the instance's own names, but support for constraints on root certificates is inconsistent across platforms.
- The CA key has to be part of backups. A new root means every device has to trust again.

Caddy has a local CA built in (`tls internal`, with the root available over the admin API). The prototype does not use it, so that the same code works with NGINX and without a proxy, and so that the CA key lives in Core's storage.

### B. Foundation domain with IP-encoded names

Every instance gets a publicly trusted wildcard certificate for a name under a domain the foundation controls, and a DNS server resolves names under it to the instance's local address. This is what Plex, Unraid, Homey and Western Digital do.

- Name layout: `*.<id>.<domain>` on the certificate, and `192-168-1-5.<id>.<domain>` as the host name. The DNS server can be stateless: it answers with the address encoded in the name. Plex answers for any ID, Unraid only for registered ones.
- The instance generates its own key and sends a signing request. The foundation-run service only answers the DNS-01 challenge. No private key ever leaves the instance.
- Most of the client exists already. `hass-nabucasa` runs an ACME client in Core that uses a DNS challenge for the remote UI name under `ui.nabu.casa`. It is tied to the cloud login today, and whether it can request a wildcard is untested.

Problems:

- **DNS rebinding protection.** Routers that filter public names resolving to private addresses break this. FRITZ!Box has the protection on by default and only allows exceptions per domain. Google and Nest Wifi and pfSense also enable it by default. Plex and Homey both document it as a support issue, and Homey falls back to plain HTTP when the secure name fails.
- **Internet dependency.** The name only resolves through public DNS. Unraid documents that its equivalent URL is unreachable during an internet outage.
- **Rate limits.** Let's Encrypt allows 50 certificates per registered domain per week. This needs an entry on the Public Suffix List, so that every instance ID counts as its own registered domain, or an agreed override. Overrides have a ceiling: nip.io reports that its limit was raised step by step to 250,000 and that a request for 500,000 was declined.
- **Privacy.** Certificate Transparency logs publish every instance ID. The wildcard keeps the addresses out of the logs.
- **Changing addresses.** A new IP address means a new host name and therefore a new origin: browser logins and the service worker start over. A per-instance DNS record avoids that, at the cost of server-side state and of publishing the private address to anyone who knows the ID.
- **Operations.** Somebody has to run the DNS and challenge service at install-base scale, and the domain must be separate from `home-assistant.io` so cookies stay isolated.

#### How Unraid does it

Tested on Unraid OS 7.4.0 with a trial license in a VM, November 2026.

- **Issuance is done by the vendor, not on the device.** The server posts its license key file to Unraid's backend and gets back a bundle with the certificate, the chain and the private key. There is no signing request and no ACME client on the device.
- **The vendor generates and holds the private key.** Anyone who obtains the license key file can fetch a valid certificate and key for that server's wildcard.
- **The certificate** is a Let's Encrypt wildcard for `*.<40-hex-id>.myunraid.net`, RSA 4096, valid 90 days. The ID is assigned by the backend.
- **DNS is scoped to known IDs.** Any address under a registered ID resolves, including addresses the server never had. An invented ID does not resolve.
- **A self-signed certificate stays active for the other names.** The server keeps a self-signed certificate for `<name>.<local TLD>` (10 years, RSA 2048) and serves it when the web UI is reached by the local name or the IP address, next to the wildcard for the myunraid.net name.
- **The rebinding check is part of provisioning.** The HTTPS-only "Strict" mode is offered only when the name resolves on the local network, and with it the web UI is unreachable by name while DNS is down.
- **Renewal looks manual** on a stock install: a button that becomes active 30 days before expiry. No scheduled caller was found, but this is not verified.
- **A license is required**, and the licensing backend rejects an emulated USB stick, so a test in a VM needs a real stick passed through.

#### The DNS half exists as open source

nip.io and sslip.io resolve any name with an embedded IPv4 or IPv6 address, for example `192-168-1-5.nip.io`, and the server can be run on one's own domain. They show that the DNS side is small and stateless. They are not a certificate solution by themselves: the domain is shared, so no user can get a wildcard for it, and a shared wildcard key was exposed and revoked there in 2015.

#### An early case of rebinding protection breaking a commercial service: Netflix, 2010

OpenWrt's web interface still shows `ihost.netflix.com` as the example in the "Domain whitelist" field of its rebinding protection. The example goes back to 2010:

- **What happened.** `ihost.netflix.com` was a public name that resolved to `127.0.0.1`. dnsmasq's rebinding protection drops loopback answers as well as private ones, so the Netflix app on iPhone and iPad stopped working behind OpenWrt and DD-WRT routers that had the protection on. Users worked around it with a per-domain exception or a local override for that one name.
- **How OpenWrt reacted.** An OpenWrt ticket from October 26, 2010 asked for an exception for `127.0.0.1`. It was closed the same day with a change that allows loopback answers by default. That default is still there (`option rebind_localhost 1`). The placeholder in the web interface was added twelve days later.
- **Today.** The name no longer has any address records, so Netflix has stopped using it.

What it shows for this option:

- **The problem is as old as the protection.** A public name that points to a non-public address has been breaking legitimate services for as long as routers have filtered it, and the answer has always been a per-domain exception set by the user.
- **A default was changed once, for loopback only.** Loopback answers are of little use to an attacker, so allowing them cost nothing. Answers with private addresses are the attack the protection exists for, so the same change cannot be expected for names like ours.
- **It is not a precedent for names that point into the local network.** Netflix pointed at the device itself. The first products that pointed public names at LAN addresses, with certificates, came later (Plex in 2015).

### C. The user's own domain through ACME

For users who own a domain, the instance requests a certificate for it directly.

- With DNS-01 the instance needs API credentials for the user's DNS provider. With HTTP-01 or TLS-ALPN-01 it needs a port reachable from the internet.
- DNS-PERSIST-01 would reduce this to one static TXT record and no credentials. Let's Encrypt announced it for the second quarter of 2026 but has frozen the rollout until an open issue in the IETF draft is resolved. It should not be planned around yet.
- Local access by that name needs a local DNS record or hairpin NAT.
- This is the one case where Caddy's built-in ACME client would be used as is. The alternative is an ACME client in Core, which also covers installs without Supervisor.

### D. Pinning in the companion apps

The apps record the instance's certificate or key during onboarding and accept only that, the way SSH does.

- Works offline and needs no infrastructure.
- Covers the apps only. Browsers offer no equivalent, so this does not provide a secure context for the web frontend.
- Useful as a complement to option A, since it removes the root install for app users.

### E. Frontend on a public origin plus Local Network Access

The frontend is served from a public HTTPS origin and talks to the local instance over plain HTTP. Chrome and Firefox now allow that after a permission prompt, and Chrome exempts such requests from mixed content blocking when the target is a private IP literal or a `.local` name.

- Chrome has had the permission since version 142, Firefox since 153, with WebSockets covered from 154. WebKit has given no signal.
- Whether the mixed content exemption covers WebSockets is not clear from Chrome's documentation.
- The frontend would no longer be served by the instance, which conflicts with local first.
- Not recommended. Listed for completeness.

### F. IETF SETTLE

SETTLE is a proposed IETF working group on secure contexts for servers on local networks. Its requirements draft from October 2026 asks for local names, operation without internet or public CAs, no automatic trust on first use, and browser support for a local trust anchor. The model is a "Referee" device on the network acting as the local CA for the others.

- The working group is still listed as proposed, and its charter milestones have passed.
- Nothing is usable until browsers implement a local trust anchor, and no browser has committed to that.
- Home Assistant is a natural Referee, and option A maps onto the model. Worth following and possibly contributing to, not something to build on now.

## What this means for the proxy

Certificate handling was one of the two reasons given for preferring Caddy on the [reverse proxy page](Reverse-proxy-Caddy-and-NGINX). With issuance in Core, most of that reason goes away:

- The local CA is generated in Core, so Caddy's internal CA is unused.
- A foundation-domain certificate needs our own DNS challenge service either way. Core already has a client for that; Caddy would need a custom DNS provider module compiled in.
- Container and Core installs get the same certificates through aiohttp, with no proxy.

What remains specific to Caddy is ready-made ACME for a user's own domain, loading new certificates through the admin API without a reload, and a memory-safe implementation. NGINX needs a file write plus a reload through Supervisor, which the NGINX variant of the prototype already does. The proxy choice can be made on footprint, configuration model and governance.

## Possible direction

1. Phase 2: certificate upload and the local CA, with dual stack. Both exist in the prototype.
2. Phase 3 proof of concept: option B as an opportunistic default. The instance obtains the certificate, tests whether its own name resolves through the resolver on the LAN, and only advertises the HTTPS URL if it does.
3. The local CA stays as the fallback for homes that are offline or behind rebinding protection.
4. HTTP stays on in every case.

## To be tested

- **Rebinding matrix.** FRITZ!Box, Nest Wifi, OpenWrt, UniFi and common ISP routers, for IPv4 and IPv6, and whether DNS over HTTPS in the browser or Private DNS on Android bypass the router's filter.
- **Offline behavior.** How long option B keeps working during an internet outage, and renewal on a 45-day cycle.
- **Passkeys.** Relying party ID on `<id>.<domain>`, and on `.local` with a local CA, in Chrome, Safari and Firefox.
- **Root install UX.** iOS profile plus the full trust switch, Android user CA, Windows, macOS, Firefox, and whether a name-constrained root is accepted on each.
- **Companion apps.** iOS trust exceptions, Android, Wear OS and the watch app against options A and B.
- **Service worker and PWA install** under each option.
- **Wildcard issuance** with the existing ACME client in `hass-nabucasa`.
- **URL selection.** Which URL Core hands to Cast, text-to-speech and webhooks once both listeners exist.

## Open decisions

- Who operates the DNS and challenge service, the foundation or Nabu Casa, and whether it is available to every installation.
- Which domain to use, and when to request the Public Suffix List entry, since listing takes time.
- Whether a local CA is something the project wants to support long term, given the support load of device trust.
- Whether HTTPS becomes the default once option B exists, or stays opt-in.

## Sources

- Let's Encrypt: [DNS-PERSIST-01](https://letsencrypt.org/2026/02/18/dns-persist-01), [deployment status thread](https://community.letsencrypt.org/t/dns-persist-01-deployment-status-and-timeline/246468), [from 90 to 45 days](https://letsencrypt.org/2025/12/02/from-90-to-45), [6-day and IP address certificates](https://letsencrypt.org/2026/01/15/6day-and-ip-general-availability), [rate limits](https://letsencrypt.org/docs/rate-limits/)
- Plex: [How Plex is doing HTTPS for all its users](https://words.filippo.io/how-plex-is-doing-https-for-all-its-users/), [secure server connections](https://support.plex.tv/articles/206225077-how-to-use-secure-server-connections/)
- Unraid: [Securing your connection](https://docs.unraid.net/unraid-os/system-administration/secure-your-server/securing-your-connection), plus a hands-on test of 7.4.0
- [nip.io and sslip.io](https://nip.io/)
- Homey: [Behind the magic, September 2018](https://homey.app/en-gb/blog/behind-the-magic-september-2018), [DNS rebinding protection thread](https://community.homey.app/t/technical-the-pros-and-cons-of-dns-rebinding-protection/59889)
- Netflix and OpenWrt: [OpenWrt ticket 8134](https://dev.archive.openwrt.org/ticket/8134), [LuCI commit e910619 that added the example](https://github.com/openwrt/luci/commit/e910619bbd67fe259ae5c709bbc78b7fd256fe84), [OpenWrt dnsmasq defaults](https://github.com/openwrt/openwrt/blob/main/package/network/services/dnsmasq/files/dhcp.conf)
- DNS rebinding protection: [FRITZ!Box](https://en.avm.de/service/knowledge-base/dok/FRITZ-Box-4020/663_No-DNS-resolution-of-private-IP-addresses), [Google Nest Wifi](https://support.google.com/googlenest/answer/9144137?hl=en), [pfSense](https://docs.netgate.com/pfsense/en/latest/services/dns/rebinding.html)
- [Public Suffix List](https://publicsuffix.org/list/public_suffix_list.dat), which lists `ui.nabu.casa`, `remotewd.com`, `myfritz.net` and `ts.net`
- IETF SETTLE: [charter](https://datatracker.ietf.org/wg/settle/about/), [draft-sweet-settle-requirements-00](https://www.ietf.org/archive/id/draft-sweet-settle-requirements-00.html), [draft-wing-settle-referee](https://datatracker.ietf.org/doc/html/draft-wing-settle-referee)
- Browsers: [Chrome Local Network Access](https://developer.chrome.com/blog/local-network-access), [Chrome HTTPS by default](https://blog.google/security/https-by-defau/?hl=en_GB), [WebAuthn RP ID deep dive](https://web.dev/articles/webauthn-rp-id?hl=en), [name constraints in Chrome](https://robalexdev.substack.com/p/name-constraint-on-chrome)
- Home Assistant: [Android network security config](https://github.com/home-assistant/android/blob/main/app/src/main/res/xml/network_security_config.xml), [iOS security exceptions](https://github.com/home-assistant/iOS/blob/main/Sources/HANetworking/Sources/SecurityExceptions.swift), [hass-nabucasa ACME client](https://github.com/NabuCasa/hass-nabucasa/blob/main/hass_nabucasa/acme.py)
