# Cryptad Release Workflow and Runbook

This document describes how to build and publish a new Cryptad node release so that running nodes can discover,
download, validate, and deploy it safely via the built‑in updater.

Contents

- Overview
- Artifacts and Keys
- Pre‑Release Checklist
- Build
- Publish To Crypta (USK/CHK)
- Staging Verification
- Production Rollout
- Emergency Procedures
- Operator Notes
- Appendix: Code Path Reference
- Release Runbook (Template)

---

## Overview

- Purpose: Publish a new Cryptad build so nodes detect `jar/<build>`, fetch dependencies from `dependencies.properties`,
  rewrite `wrapper.conf` if needed, and restart safely.
- Mechanism: Nodes subscribe to an update USK, fetch the main JAR and a dependency manifest, validate sizes/hashes, wait
  for a recent revocation check (or short grace timeout), deploy, and restart. If normal fetch stalls,
  Update‑Over‑Mandatory (UoM) can fetch from peers.
- Target JAR: The main JAR must be named `cryptad.jar` and contain `dependencies.properties` in its root.

## Artifacts and Keys

- Update key (USK): Defined by `NodeUpdateManager.UPDATE_URI`. Editions correspond to build numbers.
- Revocation key (SSK): Defined by `NodeUpdateManager.REVOCATION_URI`. Inserting content here disables auto‑updates and
  displays the inserted message.
- Main JAR path: `USK@<update-key>/jar/<BUILD_N>` where `<BUILD_N> = Version.currentBuildNumber()`.
- Dependencies: Referenced via `/dependencies.properties` inside the main JAR, with CHK URIs for external libraries.
- Changelogs:
    - `USK@<update-key>/changelog/<BUILD_N>` (short, user facing)
    - `USK@<update-key>/fullchangelog/<BUILD_N>` (long, developer friendly)
- Optional extras (derived via the same key; filenames include current build):
    - `seednodes-<BUILD_N>` → `seednodes.fref`
    - `installer-<BUILD_N>` → latest non‑Windows installer JAR
    - `wininstaller-<BUILD_N>` → latest Windows EXE
    - `iptocountryv4-<BUILD_N>` → IPv4 to country DB

## Pre‑Release Checklist

- Versioning
    - Bump Gradle `version` in `build.gradle.kts` to a new monotonically increasing build number.
    - This replaces `@build_number@` in `src/main/java/network/crypta/node/Version.kt` at build time.
    - Ensure the new build number is greater than the current `Version.currentBuildNumber()`.
- Changelogs
    - Prepare `changelog` and `fullchangelog` texts for this build.
- Dependencies
    - Review `dependencies.properties` and update entries for any changed libraries.
    - For each changed library: insert the new file to Crypta to obtain a CHK, then update `...filename`, `...size`,
      `...sha256`, and `...key` with the new values.
    - Keep classpath `order` sensible so required jars precede `cryptad.jar` (negative orders load first).
    - Required fields per dependency: `type`, `version`, `filename`, `size`, `sha256`, `key`, `order`.
    - Optional fields: `filename-regex`, `os`, `arch`, `executable`, `mustExist`.
- Optional extras (if publishing them): seednodes, installers, IP DB.

## Build

- Build: `./gradlew clean build`
    - Produces `build/libs/cryptad.jar`.
    - Gradle replaces the build number and git revision tokens in `Version.kt`.
    - The build prints SHA‑256 hashes for artifacts at the end.
    - Verify `dependencies.properties` is included in the JAR root (not in a package).
- Tests: Ensure tests pass and coverage ≥ 80% (project guideline).

## Publish To Crypta (USK/CHK)

Order matters for reliability: publish dependency CHKs first, then the main JAR edition, then changelogs and optional
extras.

1) Dependencies referenced by `dependencies.properties`

- Insert each updated dependency file to Crypta to obtain a CHK, and update the corresponding `...key`, `...size`,
  `...sha256` in the properties file.
- **Critical**: Ensure all CHK URIs are accessible before publishing the main JAR.
- Update `dependencies.properties` and rebuild `cryptad.jar` if any CHKs changed.

2) Main JAR to the update USK

- Insert `build/libs/cryptad.jar` at `USK@<update-key>/jar/<BUILD_N>` where `<BUILD_N>` is the new build number.
- The JAR must contain `dependencies.properties` at its root (verified by `MainJarDependenciesChecker`).
- Nodes will fetch, parse `/dependencies.properties`, validate/fetch dependencies, then deploy.

3) Changelogs

- Insert short and long changelog texts at `changelog/<BUILD_N>` and `fullchangelog/<BUILD_N>` under the same USK.

4) Optional extras

- Insert seednodes, installers, and IP DB at the documented docnames that include `<BUILD_N>`.

Notes

- USK/SSK insertion tooling varies. Use your preferred FCP/HTTP tooling or scripts. Example command skeletons are in the
  Runbook template.
- **Dependency Types**:
    - `CLASSPATH`: Essential JARs that must be downloaded and validated before deployment
    - `OPTIONAL_PRELOAD`: Files downloaded but not required for startup
    - `OPTIONAL_CLASSPATH_NO_UPDATE`: Optional JARs that don't trigger wrapper.conf updates
    - `OPTIONAL_ATOMIC_MULTI_FILES_WITH_RESTART`: Complex multi-file updates (e.g., wrapper binaries)

## Staging Verification

- Configure a test node to point to a staging update USK in `node.updater.URI`.
- Enable checks: `node.updater.enabled=true`; enable auto‑deploy if desired: `node.updater.autoupdate=true`.
- Observe behavior:
    - USK subscription finds edition `<BUILD_N>`; main jar blob fetch starts.
    - `dependencies.properties` is parsed; essential dependencies (`type=CLASSPATH`) are fetched/validated; optional
      ones preloaded.
    - Revocation checker runs; deployment waits for a recent success (3 DNF window) or the grace timeout.
    - `UpdateDeployContext` rewrites `wrapper.conf` if needed:
        - Ensures dependencies are ordered correctly in classpath (by `order` field)
        - Adds required JVM flags for Java ≥16: `--illegal-access=permit` and `--add-opens`
        - Handles Windows `.new` jar rotation to avoid file locking issues
        - Creates backup of current JAR as `cryptad.jar.bak`
    - Node restarts via wrapper.
- UoM path: Simulate stalled fetch/outdated build; verify Update‑Over‑Mandatory can fetch from peers and that your node
  announces availability once ready.

## Production Rollout

- Publish `jar/<BUILD_N>` and related artifacts to the production update USK.
- Monitor:
    - Peer reports and logs for update success.
    - Optional artifacts fetching (seednodes/installers/IP DB) on nodes where enabled.
- Plugin updates (if used): publish plugin jars to their USKs and ensure version ranges are compatible.

## Emergency Procedures

- Hotfix: Build `<BUILD_N+1>`, publish at `jar/<BUILD_N+1>`; nodes will pick it up.
- Revoke updater: Insert a clear message to `NodeUpdateManager.REVOCATION_URI`. Nodes will display it and disable
  auto‑update.

## Operator Notes (for node users)

- Enable updater: `node.updater.enabled=true` to check/download; `node.updater.autoupdate=true` to auto‑deploy.
- Optional: `node.updater.updateSeednodes`, `node.updater.updateInstallers`.
- Keep default `node.updater.revocationURI` unless you run your own channel.
- Run under the Java Service Wrapper for reliable updates/restarts.

## Appendix: Code Path Reference

- `NodeUpdateManager`: Orchestrates fetching, readiness checks, deployment, restart, UoM, and revocation handling.
- `MainJarUpdater`: Subscribes to update USK, fetches jar blob, parses `dependencies.properties`, coordinates dependency
  fetchers.
- `MainJarDependenciesChecker`: Parses `dependencies.properties`, validates files, preloads, and signals when ready.
- `UpdateDeployContext`: Rewrites `wrapper.conf`, ensures classpath order and JVM flags; handles Windows `.new` rotation
  and backup.
- `UpdateOverMandatoryManager`: Peer‑assisted fallback update path; announces and fetches blobs; assists with dependency
  transfer.
- `RevocationChecker`: Polls the revocation SSK; disables auto‑update and shows message if found.

---

## Release Runbook (Template)

Fill out the variables and run the commands appropriate for your environment/tooling. Commands below use pyFreenet
tools (https://github.com/hyphanet/pyFreenet).

### Prerequisites

Install pyFreenet:

```sh
pip3 install --upgrade --user pyFreenet3
```

### Variables

```sh
export BUILD_N=<NEW_BUILD_NUMBER>
export UPDATE_USK="USK@<YOUR-UPDATE-KEY>/jar/"     # trailing /jar/ important
export REVOKE_SSK="SSK@<YOUR-REVOCATION-KEY>/revoked"
export CHANGELOG_SHORT="CHANGELOG-${BUILD_N}.txt"
export CHANGELOG_LONG="FULLCHANGELOG-${BUILD_N}.txt"

# Verify build number is greater than current
```

### 1) Bump Version and Build

```sh
# Edit build.gradle.kts: set version = "${BUILD_N}"

./gradlew clean build
# Output includes SHA-256 hashes for built jars
ls -lh build/libs/cryptad.jar

# Verify dependencies.properties is included:
unzip -l build/libs/cryptad.jar | head -20
```

### 2) Update Dependencies (if any changed)

For each updated library file (e.g., `libname-<ver>.jar`):

```sh
# Upload library to get CHK using pyFreenet:
fcpupload -p 1 -e /path/to/libname-<ver>.jar
# Record the returned CHK URI from output (format: CHK@...)

# Calculate SHA-256 hash:
sha256sum /path/to/libname-<ver>.jar  # Linux
# or
shasum -a 256 /path/to/libname-<ver>.jar  # macOS

# Get file size in bytes:
stat -c%s /path/to/libname-<ver>.jar  # Linux
# or
stat -f%z /path/to/libname-<ver>.jar  # macOS

# Update dependencies.properties entries:
# - <name>.filename=libname-<ver>.jar
# - <name>.size=<bytes>
# - <name>.sha256=<sha256-hash-without-filename>
# - <name>.key=<CHK URI from fcpupload output>
# Note: Ensure all required fields are present: type, version, order, etc.
```

Rebuild `cryptad.jar` if you modified `dependencies.properties`:

```sh
./gradlew build
```

### 3) Publish Main JAR to Update USK

```sh
# Insert the main jar at edition BUILD_N under /jar/
# Use priority 1 (-r 1) and global queue (-g) for reliability
fcpput -p reboot -r 1 -g "${UPDATE_USK}${BUILD_N}" build/libs/cryptad.jar

# Verify the JAR contains dependencies.properties at root:
unzip -l build/libs/cryptad.jar | grep "dependencies.properties"
```

### 4) Publish Changelogs

```sh
# Remove /jar/ suffix and add changelog paths
fcpput -p reboot -r 1 -g "${UPDATE_USK%/jar/}/changelog/${BUILD_N}" "${CHANGELOG_SHORT}"
fcpput -p reboot -r 1 -g "${UPDATE_USK%/jar/}/fullchangelog/${BUILD_N}" "${CHANGELOG_LONG}"
```

### 5) Publish Optional Extras (if used)

```sh
# Same base key as UPDATE_USK, but with docnames including the build number
BASE_USK="${UPDATE_USK%/jar/}"

# Seednodes file (if publishing seednodes update)
fcpput -p reboot -r 1 -g "${BASE_USK}/seednodes/${BUILD_N}" /path/to/seednodes.fref

# Non-Windows installer (if publishing installer update)
fcpput -p reboot -r 1 -g "${BASE_USK}/installer/${BUILD_N}" /path/to/installer-nonwindows.jar

# Windows installer (if publishing installer update)
fcpput -p reboot -r 1 -g "${BASE_USK}/wininstaller/${BUILD_N}" /path/to/installer-windows.exe

# IPv4 country DB (if publishing IP database update)
fcpput -p reboot -r 1 -g "${BASE_USK}/iptocountryv4/${BUILD_N}" /path/to/iptocountryv4.dat
```

### 6) Staging Verification

```sh
# On a staging node, edit cryptad.ini:
# node.updater.URI=<STAGING_UPDATE_USK>
# node.updater.enabled=true
# node.updater.autoupdate=true  # Optional: auto-deploy when ready
# node.updater.revocationURI=<STAGING_REVOCATION_SSK>  # Optional: separate staging revocation

# Monitor logs for:
# - MainJarUpdater: USK subscription and jar fetch
# - MainJarDependenciesChecker: dependency parsing and validation
# - RevocationChecker: revocation check results
# - UpdateDeployContext: wrapper.conf rewrite and restart
```

### 7) Production Rollout

```sh
# Update variables to use production keys (from NodeUpdateManager):
export UPDATE_USK="<PROD_UPDATE_URI>"
export REVOKE_SSK="<PROD_REVOKE_URI>"

# Repeat steps 3-5 using production keys
# Monitor network for update adoption and any errors
```

### 8) Emergency Actions

```sh
# Revoke updater (disables auto-update on nodes):
fcpput -p reboot -r 1 -g "${REVOKE_SSK}" -
# Input revoke message directly in the terminal, such as 
# Emergency: disable this updater channel. Details: ...
# And press Ctrl+D to continue

# Hotfix: bump BUILD_N in build.gradle.kts, rebuild, publish jar/BUILD_N+1 and changelogs.
# Emergency builds should still follow the complete dependency validation process.
```

### 9) Key Rotation (if rotating update key)

TBD

### Troubleshooting

**Build Issues:**

- `dependencies.properties` missing from JAR: Check `sourceSets` configuration in `build.gradle.kts`
- Version token not replaced: Verify `@build_number@` token replacement in build process
- Dependency CHK fetch failure: Ensure all CHK URIs are accessible before publishing main JAR

**Deployment Issues:**

- Update not detected: Check USK subscription in logs, verify edition number sequence
- Dependency validation failure: Check `MainJarDependenciesChecker` logs for specific errors
- Wrapper.conf rewrite failure: Check `UpdateDeployContext` logs, verify write permissions
- Node startup failure after update: Check JVM flags for Java ≥16, verify classpath order

**Network Issues:**

- CHK insertion failure: Try different priority levels, check network connectivity
- USK insertion timeout: Use global queue (`-g` flag), verify network health
- UoM fetch issues: Check peer connections, verify UoM manager logs

---

Revision history: maintained alongside code. Update this document when build/publish tooling or process changes.
