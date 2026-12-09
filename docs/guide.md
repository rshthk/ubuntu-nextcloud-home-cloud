# Deployment and operations guide

This guide explains how to reproduce a home-hosted Nextcloud service using Ubuntu Server, Cloudflare DNS, and Cloudflare Tunnel. It is written for a new installation. The public hostname below is a placeholder: replace cloud.example.com with a domain you own. Dashboard labels can move over time; use the linked vendor documentation if the screen differs.

## 1. How the pieces fit together

- **Ubuntu Server** runs the applications and stores the files.
- **Nextcloud** provides user accounts, file access, sync, and folder/file sharing.
- **A domain registrar** manages domain ownership and renewal.
- **Cloudflare DNS** hosts the domain's DNS zone.
- **Cloudflare Tunnel** creates an outbound connection from the server to Cloudflare. No inbound router port forwarding is needed.
- **BIOS/UEFI** starts the computer at a daily time; a systemd timer asks Ubuntu to shut down at a daily time.

The tunnel is not storage or a backup. When the server, router, or home internet is off, the cloud is unavailable.

## 2. Requirements and planning

Before starting, have:

1. A computer that can run Ubuntu Server continuously or on a schedule, with wired network access recommended.
2. A domain you control and access to its registrar account.
3. A Cloudflare account.
4. A planned local storage location with enough free space and a separate backup destination.
5. Local console access to the Ubuntu Server while installing and troubleshooting.

Choose a hostname such as cloud.example.com. Record the hostname and the local Nextcloud service address. Never copy another person's domain, tunnel token, administrator credentials, or share links.

## 3. Install Ubuntu Server and Nextcloud

1. Install a supported Ubuntu Server release and create a named administrator account.
2. Complete the initial OS updates and set the correct time zone.
3. Install the Nextcloud Snap using the official Snap instructions. A typical command is:

```bash
sudo snap install nextcloud
```

4. From a computer on the same network, open the server's local address in a browser and complete the Nextcloud first-run page. Create a strong administrator password.
5. Confirm the local login page opens before exposing the service through the Internet.

Snap installation and service management details: https://docs.nextcloud.com/server/latest/admin_manual/installation/snap.html

## 4. Add the domain to Cloudflare

1. In Cloudflare, add the domain you own as a website/zone.
2. Cloudflare shows two authoritative nameservers. At the domain registrar, replace the registrar's current nameservers with exactly those two values and save.
3. Wait until Cloudflare reports the zone as active. DNS changes can take time to propagate.
4. Do not delete mail records or other existing DNS records if you use the domain for other services. Review Cloudflare's DNS import and check the records needed by those services.

The domain remains registered at its registrar; Cloudflare hosts DNS after nameserver delegation. Cloudflare does not transfer domain ownership.

## 5. Create a persistent Cloudflare Tunnel

1. In the Cloudflare dashboard, open the Zero Trust area and create a named tunnel.
2. Choose the Linux installation instructions for the server's CPU architecture. Install cloudflared using the current official instructions shown in the dashboard or Cloudflare documentation.
3. The dashboard provides a command containing a tunnel token. Run the command on the Ubuntu Server terminal, not on a separate client computer. It normally has this shape:

```bash
sudo cloudflared service install <TUNNEL_TOKEN>
```

Replace the placeholder with the token from your own dashboard. Treat the real token as a password: do not paste it into chat, screenshots, a public repository, or shell history shared with others. If it was exposed, rotate/recreate the tunnel credentials.

4. Confirm the Linux service starts and connects:

```bash
sudo systemctl status cloudflared --no-pager
sudo journalctl -u cloudflared -n 50 --no-pager
```

A tunnel showing Healthy with an active replica means the connector is connected. It does not, by itself, prove that Nextcloud is configured correctly.

Official setup: https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/

## 6. Publish the Nextcloud hostname through the tunnel

In the tunnel's public-hostname or route settings, add:

| Setting | Example |
| --- | --- |
| Subdomain | cloud |
| Domain | example.com |
| Service type | HTTP |
| Origin/service URL | http://localhost:80 |

Use the port that actually serves Nextcloud locally. Cloudflare creates or guides you through the DNS route for the hostname. Open https://cloud.example.com after the DNS zone and tunnel route are active.

No router port-forwarding rule is needed for this outbound-tunnel design. If you have an existing port-forwarding rule for another reason, do not remove it without checking what uses it.

## 7. Configure Nextcloud trusted domains

Nextcloud blocks requests whose hostnames are not explicitly trusted. On the server, inspect the existing list:

```bash
sudo nextcloud.occ config:system:get trusted_domains
```

Choose the next unused numeric index, then add the hostname without https:// or a path. For example, if index 1 is available:

```bash
sudo nextcloud.occ config:system:set trusted_domains 1 --value=cloud.example.com
sudo nextcloud.occ config:system:get trusted_domains
```

Use the next unused index from your own output; do not overwrite an existing local address. Open the public hostname again and confirm the Nextcloud login page appears without an untrusted-domain warning.

Nextcloud documentation: https://docs.nextcloud.com/server/latest/admin_manual/configuration_server/reverse_proxy_configuration.html

## 8. HTTPS and certificates

Visitors should use **https://cloud.example.com**. For a Cloudflare Tunnel public hostname, Cloudflare serves the edge HTTPS certificate after the DNS zone is active and the hostname route is configured. The certificate is managed at Cloudflare's edge and is renewed by Cloudflare; a certificate file does not need to be copied to the Ubuntu host for the example origin route below.

This guide uses HTTPS from the visitor to Cloudflare and a tunnel connection from Cloudflare to cloudflared. The local origin in the example is http://localhost:80. If you change the origin to HTTPS, configure and verify origin TLS separately; do not disable certificate verification just to make the connection work.

Check in a browser that the hostname uses HTTPS and the certificate is valid for that hostname. Do not share browser warnings as proof of a working secure setup.

Cloudflare certificate overview: https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/

## 9. Configure daily power automation

The schedule has two halves:

1. **BIOS/UEFI wakes the computer** at the chosen morning time. This happens before Ubuntu starts, so it cannot be configured by a Linux timer.
2. **Ubuntu shuts itself down** at the chosen evening time using a systemd timer.

### BIOS/UEFI wake time

1. Reboot the server and enter firmware setup (the key is commonly F2, Delete, or shown briefly at startup; check the computer manufacturer's guide).
2. Find a setting named **Auto On Time**, **RTC Alarm**, **Resume by Alarm**, or similar.
3. Enable it, select daily recurrence, and set the morning time. Save changes and exit.
4. Keep AC power connected. The setting cannot start a computer if its power supply is switched off or disconnected. Firmware menus and support for waking from a full shutdown vary by model.
5. After the change, perform a full shutdown and confirm the machine starts at the scheduled time. Do not assume the BIOS setting worked from the menu alone.

### Ubuntu scheduled shutdown

Set Ubuntu's time zone first; systemd calendar timers follow the system's local time. Check it with:

```bash
timedatectl
```

Create a one-shot shutdown service:

```bash
sudo tee /etc/systemd/system/home-server-shutdown.service >/dev/null <<'EOF'
[Unit]
Description=Shut down the home server on its daily schedule

[Service]
Type=oneshot
ExecStart=/usr/sbin/shutdown -h now
EOF
```

Create a daily timer. Replace 22:00 with the desired local shutdown time:

```bash
sudo tee /etc/systemd/system/home-server-shutdown.timer >/dev/null <<'EOF'
[Unit]
Description=Daily scheduled shutdown for the home server

[Timer]
OnCalendar=*-*-* 22:00:00
Persistent=false

[Install]
WantedBy=timers.target
EOF
```

Load and enable the timer:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now home-server-shutdown.timer
systemctl list-timers home-server-shutdown.timer
systemd-analyze calendar '*-*-* 22:00:00'
```

Use the same time in the timer and calendar check. The service will shut down the server without asking for confirmation when the scheduled time arrives. Save work and stop active transfers before that time. Persistent=false prevents a missed shutdown from being replayed immediately after a later boot.

### Verify the complete cycle

1. Confirm the Ubuntu timer is enabled and the next trigger is shown by list-timers.
2. Set a near-future BIOS wake time for a controlled test. Make sure no important upload or update is running.
3. Allow Ubuntu to shut down at its scheduled time and observe that the machine powers off.
4. Confirm BIOS/UEFI starts the machine at the chosen wake time.
5. Confirm Nextcloud and cloudflared services return automatically and the public HTTPS hostname loads.
6. Then set the regular daily schedule you intend to use.

Adjust the BIOS and Ubuntu times together. A powered-off router or internet connection still prevents remote access even if the server starts successfully.

## 10. Functional verification checklist

For a new deployment, verify these items and record the date and result in the project status file:

- [ ] Nextcloud local login page loads.
- [ ] Public hostname loads over HTTPS with a valid certificate.
- [ ] Nextcloud accepts the hostname without an untrusted-domain error.
- [ ] A small test file uploads and downloads correctly.
- [ ] A share link opens with the selected permissions and expiry.
- [ ] Access works from a device using mobile data or another network.
- [ ] Cloudflare reports the tunnel connected/healthy.
- [ ] After Ubuntu reboot, Nextcloud and cloudflared return automatically.
- [ ] BIOS daily wake and Ubuntu scheduled shutdown work on separate days.
- [ ] An independent backup exists and at least one restore has been tested.

The live project host has passed its functional checks, including login, file access, sharing, outside-network access, tunnel health, and power automation. For your own installation, repeat this checklist; the owner's results do not test your hardware, domain, or network.

## 11. Day-to-day operations

Check the tunnel service:

```bash
sudo systemctl status cloudflared --no-pager
sudo journalctl -u cloudflared -n 100 --no-pager
```

Check Nextcloud Snap and version:

```bash
sudo snap services nextcloud
sudo nextcloud.occ status
```

Restart the tunnel if needed:

```bash
sudo systemctl restart cloudflared
```

Do not routinely restart services when the system is healthy. Install updates during a planned maintenance window, then verify login, file access, and tunnel health.

## 12. Backups and recovery

A home server is a single point of failure until backups exist. Keep a separate copy on another disk or trusted backup destination; a second folder on the same server disk is not an independent backup. Back up the Nextcloud data and configuration/database consistently, following the official Nextcloud Snap backup/restore guidance. Test restoring a small file before trusting the backup. Never publish private files or backup archives in this repository.

Official Snap maintenance documentation: https://github.com/nextcloud-snap/nextcloud-snap/wiki/Backup-and-restore

## 13. Troubleshooting

| Symptom | Checks |
| --- | --- |
| Untrusted domain page | Recheck the exact hostname and the unused trusted_domains index. |
| Tunnel is disconnected | Check internet access, cloudflared service state, journal logs, and dashboard tunnel status. |
| Hostname does not resolve | Confirm Cloudflare zone is active, nameservers match at the registrar, and the public hostname route exists. |
| HTTPS certificate warning | Check that the Cloudflare zone is active and the hostname route is correct. Never bypass a certificate warning. |
| Public page works only at home | Test on mobile data, and verify that the shared hostname is used instead of a private LAN address. |
| Server wakes but site stays down | Check router/internet power, systemd services, Nextcloud status, tunnel health, and local origin port. |
| Shutdown occurs at the wrong time | Check timedatectl, the timer's OnCalendar value, and systemctl list-timers. |
| BIOS fails to power on | Verify the correct daily/RTC setting, AC power availability, firmware support, and the manufacturer's instructions. |

## 14. Security and privacy checklist

- Use unique passwords and enable two-factor authentication for accounts that support it.
- Keep Ubuntu, Nextcloud, and tunnel software updated.
- Use Nextcloud share permissions and expiry dates deliberately; revoke shares when no longer needed.
- Keep the tunnel token, passwords, recovery codes, private keys, private IPs, and real share links out of Git.
- Do not expose SSH or other local services through public hostnames unless you have a separate access-control plan.
- Maintain tested backups and a recovery plan.
- Treat public links as access credentials; anyone with the link may be able to access the shared item, depending on its settings.

## Official references

- Ubuntu Server: https://ubuntu.com/server/docs
- Nextcloud Snap install and administration: https://docs.nextcloud.com/server/latest/admin_manual/installation/snap.html
- Cloudflare Tunnel: https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/
- Cloudflare edge certificates: https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/
