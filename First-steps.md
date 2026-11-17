# First steps

## 1. Sign in

1. Open the address the installer printed, e.g. `https://192.168.1.62`.
2. Your browser warns once about the self-signed certificate. Accept it, or [install your own certificate](https://github.com/fleetpilot-dev/FleetPilot/blob/main/docs/installation.md#6-https-and-your-own-certificate).
3. Sign in as `admin` with the generated password.

## 2. Secure the admin account

- **Account → My Profile**: change the password.
- **Account → Sign-in & security**: set up two-factor sign-in (authenticator app, YubiKey or passkey).
- **System → Security center**: everything should be green on a fresh install, except checks that depend on your choices.
- **Account → Users**: create personal accounts instead of sharing `admin`. Roles: *admin* (everything), *operator* (run actions), *viewer* (read only).

## 3. Add your first server

FleetPilot connects with its own SSH key. Show it on the FleetPilot machine:

```bash
cat /opt/fleetpilot/.ssh/id_ed25519.pub
```

Then either:

- **Manage Hosts → Add Host**, then **Install key** on the host (asks once for that server's password and stores nothing), or
- append the key to `~/.ssh/authorized_keys` of the user FleetPilot should use on that server.

For updates, disk tools and SMART, that user needs root rights or a sudo rule for the package manager and `smartctl`. **Windows** hosts need the OpenSSH server feature ([Windows support](https://github.com/fleetpilot-dev/FleetPilot/blob/main/WINDOWS_SUPPORT.md)).

## 4. Explore

Servers → **Update Dashboard** for updates, **Vulnerabilities** for known CVEs, Hardware → **SMART health** for disks, **Routers** for your FRITZ!Box or OpenWrt. Every page is described in the **[user guide](https://github.com/fleetpilot-dev/FleetPilot/blob/main/docs/user-guide.md)**.

Not working? **[[Troubleshooting]]**
