# FAQ

**Does FleetPilot need an agent on my servers?**
No. It uses SSH and the systems' own APIs (Proxmox, TrueNAS, Unraid, routers, backup servers).

**Can I try it without installing?**
Yes: the [live demo](https://fleetpilot-dev.github.io/FleetPilot/demo/) is the real FleetPilot in your browser against an emulated homelab. Nothing leaves your browser.

**Which user should FleetPilot use on my servers?**
A dedicated user with FleetPilot's SSH key and sudo rights for the package manager and `smartctl`. `root` works too.

**Can I manage Windows PCs and servers?**
Yes, every release Microsoft still supports: Windows 10 and 11 (incl. LTSC and IoT) and Windows Server 2016 to 2025. Enable the OpenSSH server, add the host with an administrator account and click **Detect OS**. Details: [Windows support](https://github.com/fleetpilot-dev/FleetPilot/blob/main/WINDOWS_SUPPORT.md).

**Where is my data? Does anything leave my network?**
Everything is in `/opt/fleetpilot/data` on the FleetPilot machine. Only update checks contact GitHub; `FLEETPILOT_OFFLINE=true` in `.env` turns that off.

**Can two FleetPilot instances back each other up?**
Yes: data sync replicates a primary to a secondary instance. Set the same `SYNC_TOKEN` on both.

**Is there a phone app?**
An Android app (beta) is attached to every [release](https://github.com/fleetpilot-dev/FleetPilot/releases/latest) as a signed APK. Setup: [user guide](https://github.com/fleetpilot-dev/FleetPilot/blob/main/docs/user-guide.md#android-app-beta).

**Which languages are there?**
The interface: English, Deutsch, Français, Español, Nederlands, Italiano, plus an easy-language mode. More are welcome, see [[Translating]].

**How much of FleetPilot is written by AI?**
Too much so far, and the goal is to bring it down. The [README chart](https://github.com/fleetpilot-dev/FleetPilot/blob/main/README.md#how-much-of-fleetpilot-is-written-by-ai) shows it per month and for the whole code, and whether it is going up or down. New pull requests must be AI-free (see [[Contributing]]).

**I forgot the admin password.**
See [[Troubleshooting]].
