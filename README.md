# Home Cloud: Nextcloud on Ubuntu Server

A portfolio project documenting a working self-hosted Nextcloud deployment using Ubuntu Server, a custom domain, Cloudflare DNS, and Cloudflare Tunnel. Files stay on the home server; the tunnel publishes the service without router port forwarding.

> **Status:** The project owner reports the deployment and functional checks complete, including the power schedule. The guide uses placeholders; adapt every domain, local service, schedule, and firmware step to your own setup.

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

## Project highlights

- Ubuntu Server host with Nextcloud installed as a Snap.
- Cloudflare-managed DNS and an outbound Cloudflare Tunnel.
- HTTPS at the public hostname, with Cloudflare managing the edge certificate.
- Nextcloud trusted-domain configuration and share links.
- Daily BIOS/UEFI wake and Ubuntu scheduled shutdown automation.
- Setup, operating, troubleshooting, and verification guidance.

## Start here

Read the [deployment and operations guide](docs/guide.md). It includes prerequisites, setup sequence, copyable example commands, certificate notes, power automation, verification, troubleshooting, and security guidance.

## Verification and limitations

The owner reports that the live deployment and functional checks passed. The guide describes the checks to repeat on another installation; results depend on that host, firmware, domain, and network. A self-hosted service is unavailable when the server, router, or home internet is off. Backups must be stored separately; a tunnel is not a backup.

## Security

Never commit real tunnel tokens, passwords, recovery codes, private keys, personal files, local IP addresses, or real share links. See [SECURITY.md](SECURITY.md).

## License

Documentation is released under the MIT License; see [LICENSE](LICENSE).
