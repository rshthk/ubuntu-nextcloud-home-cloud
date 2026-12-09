# Verification and project status

## Reference deployment status

The project owner reports the reference installation is **complete and working**. The reported checks cover the Nextcloud login page, file sharing, access from another network, Cloudflare Tunnel health, and the BIOS/UEFI wake plus Ubuntu shutdown schedule.

These results apply to the reference computer and network. They do not guarantee that another person's hardware, ISP, DNS setup, firmware, or schedule will behave the same way.

## Reproduce the checks

Record a date and result for each item when setting up your own environment.

| Check | How to verify | Result |
| --- | --- | --- |
| Local Nextcloud | Open the server's LAN address and sign in | [ ] |
| Trusted hostname | Open the public hostname; no untrusted-domain page should appear | [ ] |
| HTTPS certificate | Browser shows HTTPS and a valid hostname certificate | [ ] |
| Tunnel connection | Cloudflare dashboard shows the tunnel connected/healthy | [ ] |
| File transfer | Upload a small test file, download it, and compare the contents | [ ] |
| Share permissions | Test a share using the intended access level and expiry | [ ] |
| Outside-network access | Open the hostname from mobile data or another network | [ ] |
| Service recovery | Reboot Ubuntu and confirm Nextcloud and `cloudflared` return | [ ] |
| BIOS/UEFI wake | Shut down fully and confirm the firmware starts the server | [ ] |
| Scheduled shutdown | Confirm the systemd timer powers down at the chosen local time | [ ] |
| Backup restore | Restore a test file from a separate backup destination | [ ] |

## Evidence to keep privately

Keep the tunnel token, administrator passwords, recovery codes, local IP addresses, private share links, and user files out of GitHub. Store a private maintenance log with dates and results if you need a record of your own installation.
