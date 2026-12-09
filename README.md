# Home Cloud: Nextcloud on Ubuntu Server

A self-hosted file cloud built with Ubuntu Server, Nextcloud, a custom domain, Cloudflare DNS, and Cloudflare Tunnel. Files remain on the home server; the outbound tunnel publishes the service without router port forwarding.

## Implementation status

**Complete and working on the project host.** The deployment and functional checks have passed. The completed setup includes the custom hostname, Nextcloud trusted-domain configuration, Cloudflare Tunnel service, and daily power automation using BIOS/UEFI wake plus a scheduled Ubuntu shutdown.

This repository is a reusable guide. Replace cloud.example.com, local service details, and schedule times with values for your own environment.

## Architecture

```mermaid
flowchart LR
    A["Browser or mobile app"] -->|"HTTPS: cloud.example.com"| B["Cloudflare DNS and edge"]
    B --> C["Cloudflare Tunnel"]
    C --> D["cloudflared on Ubuntu"]
    D --> E["Nextcloud"]
    E --> F["Server storage"]
    G["BIOS / UEFI wake schedule"] --> H["Ubuntu boots services"]
    H --> D
```

## What this project covers

- Ubuntu Server installation and Nextcloud Snap setup.
- Domain registration and Cloudflare nameserver configuration.
- Persistent Cloudflare Tunnel with a public hostname.
- Nextcloud trusted-domain configuration and HTTPS certificate notes.
- Daily BIOS/UEFI power-on and Ubuntu scheduled shutdown.
- Functional verification, routine operation, troubleshooting, and security.

## Start here

Follow the [deployment and operations guide](docs/guide.md) in order. It includes prerequisites, example commands, the BIOS and systemd schedule, certificate information, a verification checklist, and recovery guidance.

## Operational note

A self-hosted cloud is available only while the server, router, and home internet are on. Cloudflare Tunnel provides a network path; it is not file storage or a backup. Keep separate backups and test restoring them.

## Security

Never commit real tunnel tokens, passwords, recovery codes, private keys, private IP addresses, personal files, or live share links. See [SECURITY.md](SECURITY.md).

## License

Documentation is released under the MIT License; see [LICENSE](LICENSE).
