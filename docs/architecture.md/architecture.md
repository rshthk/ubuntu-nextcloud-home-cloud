# Architecture

## Request path

```mermaid
flowchart LR
    A["Visitor browser"] -->|"HTTPS"| B["Cloudflare DNS and edge"]
    B --> C["Cloudflare Tunnel"]
    C --> D["cloudflared service"]
    D --> E["Nextcloud on Ubuntu Server"]
    E --> F["Server storage"]
    G["BIOS / UEFI RTC wake"] --> H["Ubuntu starts services"]
    H --> D
```

## Components and responsibilities

| Component | Responsibility | Runs or lives at |
| --- | --- | --- |
| Domain registrar | Owns registration and renewal for the domain | Registrar account |
| Cloudflare DNS | Publishes DNS records and delegates the zone | Cloudflare account |
| Cloudflare Tunnel | Provides an outbound path from the home server to Cloudflare | Cloudflare edge + home server connector |
| `cloudflared` | Keeps the tunnel connection available as a Linux service | Ubuntu Server |
| Nextcloud | Accounts, file sync, uploads, downloads, and share permissions | Ubuntu Server |
| Server disk | Stores the Nextcloud files and application data | Home server |
| BIOS/UEFI RTC wake | Starts the computer at the configured time | Server firmware |
| systemd timer | Requests a scheduled Ubuntu shutdown | Ubuntu Server |

## Network boundaries

The server initiates the tunnel connection outward. In this design, no inbound router port-forwarding rule is required. The visitor connects to the public hostname over HTTPS; Cloudflare forwards the request through the existing tunnel to the configured local Nextcloud service.

The browser-to-Cloudflare connection uses the Cloudflare edge certificate. The tunnel protects the path from Cloudflare to the connector. The example origin is local HTTP on the server; if you choose an HTTPS origin, configure origin TLS and certificate validation deliberately.

## Availability and data ownership

Cloudflare provides DNS and network routing. It does not hold the Nextcloud files. File data remains on the configured server storage. The service is unavailable when the computer, router, or home internet is off. A tunnel is not a backup: keep an independent copy and test restoring it.

## Related documentation

- [Deployment guide](guide.md)
- [Power automation](power-automation.md)
- [Operations runbook](operations-runbook.md)
- [Verification checklist](verification.md)
