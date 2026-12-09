# Daily power automation

This design uses firmware for morning power-on and Ubuntu for evening shutdown. Firmware runs before Ubuntu, so the operating system cannot wake a fully powered-off computer by itself.

## Schedule at a glance

| Stage | Mechanism | Example |
| --- | --- | --- |
| Morning start | BIOS/UEFI RTC or Auto On schedule | Daily at 07:00 |
| Service startup | Ubuntu system services | Nextcloud and `cloudflared` start on boot |
| Evening stop | systemd timer and one-shot service | Daily at 22:00 |

Choose times that fit your household. The example times are placeholders.

## 1. Configure BIOS/UEFI wake

1. Restart the server and enter firmware setup. The key is model-specific; common keys include F2 or Delete.
2. Find an option such as **Auto On Time**, **RTC Alarm**, **Resume by Alarm**, or **Wake System From S5**.
3. Enable it, choose daily recurrence, and set the morning time.
4. Save and exit firmware setup.
5. Keep the server's AC power connected. A firmware timer cannot turn on a machine with its power supply disconnected or switched off.
6. Test a full shutdown and confirm the computer starts at the chosen time. Firmware labels and support for waking from shutdown vary by model.

Use the computer manufacturer's manual when the setting is named differently. Do not assume the setting worked until a full off/on cycle has passed.

## 2. Create the Ubuntu shutdown service

Check the server's time zone first:

```bash
timedatectl
```

Create a one-shot service:

```bash
sudo tee /etc/systemd/system/home-server-shutdown.service >/dev/null <<'EOF'
[Unit]
Description=Shut down the home server on its daily schedule

[Service]
Type=oneshot
ExecStart=/usr/sbin/shutdown -h now
EOF
```

## 3. Create the daily timer

Replace `22:00` with the desired local shutdown time:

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

Use the same time in the timer and calendar check. The timer shuts down without an interactive prompt, so finish uploads, updates, and other work before the scheduled time. With `Persistent=false`, a missed shutdown is not replayed immediately after a later boot.

## 4. Verify the full cycle

1. Confirm `systemctl list-timers` shows the next shutdown.
2. Set a near-future firmware wake time for a controlled test.
3. Confirm Ubuntu shuts down at the timer time.
4. Confirm BIOS/UEFI starts the computer at the configured wake time.
5. Confirm Nextcloud and `cloudflared` return automatically.
6. Open the public HTTPS hostname and verify the login page.
7. Once the test succeeds, set the regular schedule.

The router and internet connection must also be powered for remote access. Server wake automation does not switch on networking equipment.
