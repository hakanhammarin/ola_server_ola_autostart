# OLA 10mila – Autostart Service

Systemd service that starts the OLA Java server automatically on boot and restarts it on failure.

## Requirements

| Requirement | Value |
|---|---|
| OS | Ubuntu 24.04.3 LTS |
| Java | OpenJDK 17 (`/usr/bin/java`) |
| Install directory | `/opt/OLA_6` |
| Run as user | `user` |

## Files

| File | Description |
|---|---|
| `ola10mila.sh` | Original startup script (kept for reference) |
| `ola10mila.service` | Systemd service unit |

## Install

```bash
sudo cp ola10mila.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable ola10mila
sudo systemctl start ola10mila
```

## Common commands

```bash
# Check status
sudo systemctl status ola10mila

# Stop the server
sudo systemctl stop ola10mila

# Restart the server
sudo systemctl restart ola10mila

# Disable autostart
sudo systemctl disable ola10mila

# View live logs
journalctl -u ola10mila -f

# View last 100 log lines
journalctl -u ola10mila -n 100
```

## Uninstall

```bash
sudo systemctl stop ola10mila
sudo systemctl disable ola10mila
sudo rm /etc/systemd/system/ola10mila.service
sudo systemctl daemon-reload
```
