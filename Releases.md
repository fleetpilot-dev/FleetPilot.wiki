# Releases (for maintainers)

Releases are prepared by a workflow, published by another, and signed with the maintainer's own key.

| Kind | From | Example |
|---|---|---|
| `beta` | `main` | 1.8.1 → 1.9.0-beta.1 → 1.9.0-beta.2 |
| `release` (main release) | `main` | 1.9.0-beta.2 → 1.9.0 |
| `patch` (subrelease) | `main` | 1.8.0 → 1.8.1, only while `main` is not on a beta |
| `hotfix` | `release/X.Y` | 1.8.1 → 1.8.2 while `main` already has 1.9 work |
| `major` | `main` | 1.9.0 → 2.0.0 |

## Steps

1. **Actions → Prepare release → Run workflow**, choose the kind (optionally an exact version).
2. In the finished run, click **Open the pull request**, then **Create pull request**. It sets the version and closes the changelog section.
3. Merge it when the checks pass.
4. Sign and push the tag (the commands are in the pull request):
   ```bash
   git fetch origin && git checkout main && git pull
   ```
   ```bash
   git tag -s vX.Y.Z -m "FleetPilot vX.Y.Z"
   ```
   ```bash
   git push origin vX.Y.Z
   ```
5. The **Release** workflow builds the source archive, SBOM, signed APK, checksums and provenance and publishes the release.

**Hotfix:** the first run creates `release/X.Y` from the newest stable tag and stops. Merge the fix into that branch by pull request, run *hotfix* again, release, then merge `release/X.Y` back into `main`.

The workflow refuses to run when nothing is under *Unreleased* in the changelog. Details: [CONTRIBUTING.md → Releases](https://github.com/fleetpilot-dev/FleetPilot/blob/main/CONTRIBUTING.md#releases).
