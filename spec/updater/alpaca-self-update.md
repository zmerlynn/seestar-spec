# Updater: Alpaca self-update (firmware 10.03)

Firmware 10.03 ships an optional ASCOM Alpaca server, a .NET web service installed under `/etc/zwo/Alpaca`. It has its own update channel from the internet, separate from the app-pushed firmware package ([updater chapter](index.md)) and with different checks. This part specifies that channel. The Alpaca device protocol itself is not specified here. The app's "Seestar Alpaca" switch is described in [device state and settings](../control/device-state-and-settings.md).

Basis: static reading of the 10.03 Alpaca assemblies and scripts (64-bit installed tree and update archive, 32-bit packages) and the imager's launch code. One statement is OBSERVED and dated. Nothing here was validated by running an update. Server-side behaviour is unresolved (server-side).

`~pi` below is the home directory of the device user `pi`.

## Service and access

R24. The Alpaca server is off by default. When it is enabled, the imager starts it as `pi` (`sudo -u pi /etc/zwo/Alpaca/Alpaca.sh start`). A watchdog script restarts it whenever it exits. READ. Exit status 100 means "updated". On that status the watchdog remounts root read-write and restarts the server; it does not itself fetch or install anything. READ.

R24a. Defaults when no setting is saved. READ.

| Setting | Default |
|---|---|
| HTTP port | 32323, all interfaces (remote access enabled) |
| Authentication | Off: the web pages and the Alpaca REST API need no login |
| HTTPS | Off. When enabled, HTTPS listens on the next port (32324 by default) on all IPv4 interfaces even if remote access is disabled, and HTTP stays on as well |

Saved settings can change these. On the S50 Pro running 10.03 (OBSERVED 2026-12-01) the service was not running, nothing listened on 32323 or 32324, and the saved server settings file was empty, so these defaults would apply when it is enabled.

R24b. When HTTPS is enabled and its certificate file is missing, the server generates a self-signed RSA-2048 certificate for the local names. It stores it with its private key as `~pi/ascom/UnsafeAutoSSL.pfx`, protected by a password that is fixed in the application. READ. The fixed password protects nothing on its own; the file's permissions are the only protection for the key (INFERRED). The key is generated on each device, so the password does not imply a shared key (INFERRED). This certificate serves incoming HTTPS only; it plays no part in checking updates (READ).

## Update check

R25. The server checks for an update when its `/update` web page opens, when the user presses the page's check button, and when the user switches between the official and beta channels. A check fetches metadata only; it downloads no package. READ. A separate check at startup lists the upstream ASCOM project's releases on GitHub and installs nothing. READ.

R25a. A check makes two HTTPS GET requests. READ.

| Request | Path | Query |
|---|---|---|
| Version | `/opercenter/v1/alpaca/version-latest` | `firmwareCategory=<n>&category=1&upgradeCategory=1` |
| Package | `/opercenter/v1/alpaca/debfile-latest` | `firmwareCategory=<n>` |

- **Host:** `api.zwoastro.com` for the official channel, `api-zwoastro-test.zwoastro.cn` for beta.
- **Category `<n>`:**
  - 3: a Seestar on the RV1126BP (64-bit)
  - 2: other Seestars
  - 1 and 4: ASIAIR boxes

  An unrecognised model gets no valid query.
- **Headers:** `Accept: application/json` and `x-lang` (`zh-cn` for a Chinese locale, otherwise `en`).
- **Not sent:** no credential, device identity or request signature.
- **Timeouts:** 10 s for the version request, 3 s for the package request.

R25b. From the version response the server uses `number` and `releaseLog`. From the package response it uses `fileName`, `fileSize`, `fileSha` (SHA-256, hex) and `fileUrl`. READ. Both responses are read from a `data` object when `code` is 200, and otherwise from the top level. A non-200 HTTP status is logged but parsing continues. READ. The release notes are shown as text, not markup. READ.

R25c. An update is offered whenever the advertised `number` differs from the installed version, compared as strings ignoring case. There is no ordering, so an older version is offered like a newer one. READ.

## Installation

R26. Installation starts only from the page's "Update Now" action. No timer, startup path, hosted service or REST endpoint was found that downloads or installs. READ (bounded to the shipped assemblies). With authentication off, anyone who can reach the web page can trigger the install; no human approval is enforced (INFERRED). That person cannot choose the package: the package comes from the metadata server.

R26a. Download. READ.

- The server takes `fileUrl` from the package metadata as given. It requires only an absolute URL: there is no host check, no same-origin check and no HTTPS-only rule.
- It writes the body to `/tmp/zwo/update/<fileName>.ASIDwn`, checks the byte count against `fileSize` and the SHA-256 against `fileSha`, then renames the file to `/tmp/zwo/update/<fileName>`.
- `fileName` is joined to that directory without sanitising: an absolute name or `..` lands the file elsewhere, wherever `pi` can write.
- The download is written to disk in full before the size is checked; it is not cut off at the advertised size.

R26b. The SHA-256 and the URL come from the same response. There is no package signature, no pinned key and no rollback check in this channel. The firmware package's signature checks ([OTA package handling](ota-package-handling.md)) are not called. READ.

R26c. Install. The server runs `/etc/zwo/Alpaca/AlpacaUpdate.sh` on the downloaded file, as `pi`. READ.

- **RV1126BP (64-bit):** `unzip -o <file> -d /`, without `sudo`. The archive can write any path under `/` that `pi` can write; no path traversal is needed. A failed unzip ends with an error and is not rolled back.
- **Other boards (32-bit):** `sudo mount -o remount,rw /`, then `sudo dpkg -i <file>`. The package's maintainer scripts run as root. The script prints success even if the remount or `dpkg` failed, and the server treats that output as success.

After reported success the server waits five seconds and exits with status 100, so the watchdog restarts it (R24). READ.

R26d. On one S50 Pro running 10.03, `pi` could run `sudo` without a password ([storage and update paths R19b](storage-and-update-paths.md#update-channels)). OBSERVED 2026-12-01. Where that holds, the absence of `sudo` in the RV1126BP install is not a boundary: code the archive plants as `pi` can then run as root. An example is a script under `~pi/ASIAIR` that the boot scripts later launch with `sudo`. INFERRED. On that unit, `~pi/ASIAIR/bin` and its programs are owned by `pi` and group-writable. `/etc/zwo/Alpaca` is owned by `pi`, and so are the self-contained .NET runtime files in it. So `pi` can replace the server's runtime without any update. OBSERVED 2026-12-01.

## Trust summary

R27. INFERRED from R25 to R26.

| Attacker | What they can do | What stops them |
|---|---|---|
| Anyone on the telescope's network, service enabled with defaults | Open the page and trigger a check or the install of whatever the vendor server currently offers, including an older version | Nothing in the application |
| Network attacker who can redirect or intercept traffic | Nothing beyond the above, unless the device trusts their certificate | Default HTTPS certificate and host-name validation on the metadata requests (subject to the device's trust store and clock) |
| A compromised or impersonated metadata service the device accepts | Choose the payload, its hash and its download host. Plant a file anywhere `pi` can write through `fileName`. Make the device fetch any URL it can reach, including local-network hosts. After an install: code as `pi` (RV1126BP) or root (`dpkg` path), and root where `pi` has passwordless `sudo` (R26d) | Only that someone must trigger the install (R26) |

A client or stand-in device that implements this channel MUST NOT rely on the metadata hash as authentication of the publisher. It SHOULD verify a signature over the package before installing. INFERRED (requirement).

## Open questions

- Whether other telescopes run the Alpaca service, and with what saved access, authentication and HTTPS settings. unresolved; on the S50 Pro observed it was off with no saved settings (R24a).
- What the vendor service returns for each category, and whether it ever serves a non-HTTPS or off-domain `fileUrl`. unresolved (server-side).
- The permissions of a generated certificate file. unresolved (HTTPS has never been enabled on the observed unit).
