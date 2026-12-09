# Home Cloud

A self-hosted file cloud built with **Ubuntu Server**, **Nextcloud**, **Cloudflare DNS**, and **Cloudflare Tunnel**. This repository documents the full setup, power automation, routine operations, and verification so another home-lab user can reproduce it.

> **Reference deployment: complete and working.** The project owner reports successful checks for Nextcloud login and sharing, access from outside the home network, tunnel health, and the scheduled BIOS/UEFI wake and Ubuntu shutdown. See the [verification notes](docs/verification.md).

## Project overview

| Area | Design |
| --- | --- |
| Server | Ubuntu Server on a home computer |
| File platform | Nextcloud Snap |
| Public access | Custom hostname routed through Cloudflare DNS and an outbound Cloudflare Tunnel |
| Router | No inbound port-forwarding rule is needed for this tunnel design |
| HTTPS | Cloudflare edge certificate for the public hostname |
| Power automation | BIOS/UEFI starts the computer; a systemd timer shuts Ubuntu down |
| Data | Files are stored on the configured home-server storage |

## Architecture

```mermaid
flowchart LR
    A["Browser or mobile app"] -->|"HTTPS"| B["Cloudflare DNS and edge"]
    B --> C["Cloudflare Tunnel"]
    C --> D["cloudflared on Ubuntu"]
    D --> E["Nextcloud"]
    E --> F["Home-server storage"]
    G["BIOS / UEFI wake schedule"] --> H["Ubuntu starts services"]
    H --> D
```

Cloudflare provides DNS and the network path; it does not store the files. The server opens the tunnel connection, so the setup does not require an inbound router port-forward. The service is reachable only while the server, router, and home internet connection are on.

## Documentation

| Guide | Contents |
| --- | --- |
| [Architecture](docs/architecture.md) | Components, request path, network boundaries, and data location |
| [Deployment guide](docs/guide.md) | Ubuntu, Nextcloud, domain, Cloudflare Tunnel, hostname, HTTPS, and setup sequence |
| [Power automation](docs/power-automation.md) | BIOS/UEFI wake, systemd shutdown timer, and full-cycle checks |
| [Operations runbook](docs/operations-runbook.md) | Service status, logs, maintenance, and troubleshooting |
| [Verification checklist](docs/verification.md) | Owner-reported reference results and a checklist for your own installation |
| [Security policy](SECURITY.md) | Secret handling and reporting a security concern |

## Getting started

1. Read the [architecture](docs/architecture.md) and [requirements](docs/guide.md#2-requirements-and-planning).
2. Follow the [deployment guide](docs/guide.md) from beginning to end, replacing example values with your own.
3. Configure the [power schedule](docs/power-automation.md) and verify the complete shutdown and wake cycle on your hardware.
4. Record your results with the [verification checklist](docs/verification.md).

## Safety and limitations

- The examples use the reserved placeholder hostname cloud.example.com. Use a domain you control.
- Never publish tunnel tokens, passwords, recovery codes, private keys, private IP addresses, personal files, or live share links.
- A tunnel is not a backup. Keep separate backups and test restoring files.
- A daily shutdown saves power but makes the service unavailable until the next scheduled start.
- BIOS/UEFI menu names and wake support vary by hardware; verify behavior on the target computer.

## License

Documentation is released under the [MIT License](LICENSE).
