# Home Cloud: Nextcloud on Ubuntu Server

A self-hosted file cloud built with **Ubuntu Server**, **Nextcloud**, and **Cloudflare Tunnel**. The files stay on the home server; Cloudflare provides DNS and a secure path from the public hostname to the service without router port forwarding.

> **Project status:** The owner reports the deployment and functional checks are complete. The BIOS wake and scheduled Ubuntu shutdown process is documented below as the power automation setup. Replace every example hostname and time with values for your own installation.

## What this project demonstrates

- Installing and operating Nextcloud on an Ubuntu Server host.
- Publishing a home service through Cloudflare Tunnel without inbound router ports.
- Using a custom domain with Cloudflare-managed DNS and HTTPS.
- Configuring Nextcloud trusted domains and public share links.
- Automating daily power-on in BIOS/UEFI and shutdown in Ubuntu.
- Documenting operational checks, recovery steps, and security practices.

## Architecture

```mermaid
flowchart LR
    V["Visitor or mobile app"] -->|"HTTPS: cloud.example.com"| CF["Cloudflare DNS and edge"]
    CF -->|"Outbound tunnel connection"| T["cloudflared service"]
    T -->|"Local HTTP: localhost:80"| NC["Nextcloud on Ubuntu Server"]
    NC --> D["Server storage"]
    BIOS["BIOS / UEFI wake timer"] -->|"Scheduled power-on"| U["Ubuntu services start"]
    U --> T
    U --> NC
```

A visitor connects to the public hostname. Cloudflare sends the request through the tunnel connection initiated by the server, and cloudflared forwards it to the local Nextcloud service. Nextcloud applies its account and sharing permissions before accessing server storage. Cloudflare does not store the files.

## Components

| Component | Role |
| --- | --- |
| Ubuntu Server | Runs the cloud services and stores data |
| Nextcloud | Web interface, accounts, file sync, and sharing |
| Cloudflare DNS | Resolves the chosen hostname |
| Cloudflare Tunnel (cloudflared) | Connects the server outward to Cloudflare; avoids router port forwarding |
| Domain registrar | Owns the domain registration; its nameservers point to Cloudflare |
| BIOS/UEFI and Ubuntu timer | Power the machine on in the morning and shut it down at the chosen time |

## Documentation

1. [Architecture and request flow](docs/architecture.md)
2. [Complete setup guide](docs/setup.md)
3. [Daily operation and maintenance](docs/operations.md)
4. [Power automation: BIOS wake and Ubuntu shutdown](docs/power-scheduling.md)
5. [Troubleshooting](docs/troubleshooting.md)
6. [Security, HTTPS, and backups](docs/security-and-privacy.md)
7. [Project status and verification](docs/progress.md)

## Quick start

The guide is written for a fresh Ubuntu Server host and an existing domain managed in Cloudflare. It uses cloud.example.com as a placeholder. Follow the setup guide in order; do not paste anyone else's tunnel token or use their domain values.

## Verification

The project owner reports that the live deployment and its functional tests passed, including access to the Nextcloud login page, tunnel health, file access, sharing, and access from outside the home network. See the verification notes in docs/progress.md. Power automation is described as the final operating configuration, with a reboot and timer check included so another administrator can verify it on their own machine.

## HTTPS and certificates

Visitors use https://cloud.example.com. Cloudflare issues and renews the edge certificate for an active hostname. In this example the tunnel forwards to http://localhost:80 on the server; a separate public-facing certificate on the local Nextcloud origin is not required for that route. See the HTTPS and certificate notes in docs/security-and-privacy.md before adapting the origin protocol.

## Safety and privacy

- Never publish Cloudflare tunnel tokens, passwords, recovery codes, private keys, personal file samples, or private IP addresses.
- Keep Ubuntu and Nextcloud updated, use unique strong passwords, and enable two-factor authentication where available.
- A tunnel is not a backup. Keep an independent copy of important files and test restoring it.
- The cloud is unavailable while the server, router, or home internet is off.

See SECURITY.md for reporting and secret-handling guidance.

## Reuse

This repository is an implementation guide, not a one-click installer. Hardware firmware, domain registration, storage layout, and menu names vary. Use the placeholders and verify each step against the official documentation linked in the guides.

## License

Documentation is provided under the MIT License. See LICENSE.
