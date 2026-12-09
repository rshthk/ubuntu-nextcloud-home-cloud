# Operations runbook

Use these checks when operating or diagnosing a home-hosted Nextcloud server. Run commands on the Ubuntu Server itself.

## Service health

Check the tunnel service:

```bash
sudo systemctl status cloudflared --no-pager
sudo journalctl -u cloudflared -n 100 --no-pager
```

Check the Nextcloud Snap:

```bash
sudo snap services nextcloud
sudo nextcloud.occ status
```

Check the scheduled shutdown timer:

```bash
systemctl list-timers home-server-shutdown.timer
sudo systemctl status home-server-shutdown.timer --no-pager
```

Restart the tunnel only when it is unhealthy or after a relevant configuration change:

```bash
sudo systemctl restart cloudflared
```

## If the public site is unavailable

Work from the home network outward:

1. Confirm the server is powered on and Ubuntu has booted.
2. Check that the router and home internet are working.
3. Check Nextcloud with `sudo snap services nextcloud`.
4. Check `cloudflared` with `sudo systemctl status cloudflared --no-pager`.
5. Check the Cloudflare dashboard for tunnel health and the hostname route.
6. Confirm the public DNS hostname and HTTPS certificate load in a browser.
7. Review the [troubleshooting table in the deployment guide](guide.md#13-troubleshooting).

A healthy tunnel alone does not prove the local Nextcloud service or hostname configuration is correct.

## Updates and maintenance

- Install Ubuntu, Nextcloud, and tunnel updates during a planned maintenance window.
- Before a scheduled shutdown, finish uploads and avoid beginning large transfers close to the cutoff.
- After maintenance or a reboot, verify Nextcloud, tunnel health, login, and file access.
- Keep a separate backup and periodically test a restore. A second directory on the same disk is not an independent backup.

## Expected availability

The service depends on the server, router, and home internet being on. A daily shutdown saves power but makes the cloud unavailable outside the scheduled operating window.
