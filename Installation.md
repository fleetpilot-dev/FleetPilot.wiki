# Installation

FleetPilot runs on one machine in your network and reaches your servers over SSH. Pick one way:

## Proxmox VE (recommended)

In the **Shell** of your Proxmox node:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/ChristianHandy/FleetPilot/main/proxmox/fleetpilot-lxc.sh)"
```

It creates an unprivileged Debian container, installs FleetPilot with HTTPS, and prints the address and the admin password. The password is also saved in `/root/fleetpilot-credentials.txt` inside the container.

## Debian, Ubuntu or Raspberry Pi OS

As root on the machine:

```bash
curl -fsSL https://raw.githubusercontent.com/ChristianHandy/FleetPilot/main/install.sh | bash
```

Then open `https://<server-ip>` and sign in as `admin` with the password the installer shows. **Write it down: it is shown once.**

Read the scripts before you run them, as with any `curl | bash`.

## Options

Set them in front of the command, for example `FP_NONINTERACTIVE=1 FP_EXTRAS=yes bash`:

| Variable | Default | Meaning |
|---|---|---|
| `FP_NONINTERACTIVE` | `0` | `1` never asks questions |
| `FP_HTTPS` | `yes` | `no` serves plain HTTP on port 5000 (trusted networks only) |
| `FP_ADMIN_PASSWORD` | generated | First admin password (at least 12 characters) |
| `FP_EXTRAS` | `yes` on a Pi | Fan, IPMI and USB-HID tools |
| `FP_BRANCH` | `main` | Branch or tag to install, e.g. `v1.8.1` |

Everything else (unattended installs, your own certificate, ports, backups, high-security settings, uninstalling): **[installation guide](https://github.com/ChristianHandy/FleetPilot/blob/main/docs/installation.md)** ([Deutsch](https://github.com/ChristianHandy/FleetPilot/blob/main/docs/de/installation.md), [简体中文](https://github.com/ChristianHandy/FleetPilot/blob/main/docs/zh-CN/installation.md)).

Next: **[[First steps]]**
