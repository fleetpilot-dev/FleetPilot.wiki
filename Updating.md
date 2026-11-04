# Updating FleetPilot

Data and settings are always kept. Any of these works:

- **Web UI:** *System → FleetPilot update* (admins).
- **Installer:** run the same `install.sh` command again.
- **Proxmox container:** run the helper script again with `-- update <container ID>`:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/ChristianHandy/FleetPilot/main/proxmox/fleetpilot-lxc.sh)" -- update <container ID>
```

Before a major update, download a backup under *System → Backups*. After an update, reload the browser page once.

**Updating from 1.7 or older:** change the SSH passwords that were stored for scheduled shutdowns or in the server registry; older versions exposed them to signed-in users ([GHSA-8hxm-cf9h-9wc2](https://github.com/ChristianHandy/FleetPilot/security/advisories/GHSA-8hxm-cf9h-9wc2), [GHSA-7h7w-wfff-7p6w](https://github.com/ChristianHandy/FleetPilot/security/advisories/GHSA-7h7w-wfff-7p6w)).

## Verify a download

Every [release](https://github.com/ChristianHandy/FleetPilot/releases) carries the source archive, an SBOM, `SHA256SUMS`, the signed Android APK and Sigstore-signed build provenance:

```bash
sha256sum -c --ignore-missing SHA256SUMS
```

```bash
gh attestation verify fleetpilot-X.Y.Z.tar.gz --repo ChristianHandy/FleetPilot
```

Release tags are signed with the maintainer's OpenPGP key; see [Verifying a release](https://github.com/ChristianHandy/FleetPilot/blob/main/SECURITY.md#verifying-a-release).

## Versions

`X.Y.Z` follows [semantic versioning](https://semver.org). Betas (`1.9.0-beta.1`) are marked as pre-releases; a hotfix release is named "(hotfix)". What changed: [CHANGELOG](https://github.com/ChristianHandy/FleetPilot/blob/main/CHANGELOG.md).
