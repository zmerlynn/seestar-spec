# Updater: Device storage and update paths (firmware 10.03)

This part maps a Seestar's storage and filesystem, and says which part of it each kind of update writes. It is for judging which installed software a vendor update can replace and which stays at the factory image. The protocol for delivering a package is in [the updater chapter](index.md); the separate Alpaca self-updater is in [Alpaca self-update](alpaca-self-update.md).

Basis: static reading of the firmware 10.03 packages (64-bit and 32-bit), with comparisons against 9.75 and 9.31; one OBSERVED statement is dated. Partition declarations, script commands and version strings are READ. Mount bindings that no shipped file states are INFERRED, and say so. A script command that writes a path establishes an attempted write, not a successful one on any unit. Nothing here was validated by installing an update.

`~pi` below is the home directory of the device user `pi`.

## Partition layout

R15. Every 10.03 kernel image (`update.img`) declares a GPT partition map in its parameter block. The map is the same for all 64-bit models (S30 Pro, S50 Pro, S30 Plus) and the same for all 32-bit models (S30, S50), and is unchanged from 9.31 and 9.75. READ. Sizes are in 512-byte sectors; the MiB columns are that arithmetic, not a measured device geometry (INFERRED). Partition numbers follow declaration order (READ for 32-bit, where the boot script and the S50 by-name links number them; INFERRED for 64-bit).

64-bit (RV1126BP):

| # | Name | Start MiB | Size MiB | Role |
|---:|---|---:|---:|---|
| 1 | `uboot` | 8 | 4 | U-Boot and ARM Trusted Firmware image. READ. |
| 2 | `misc` | 12 | 4 | Boot-control block; not mounted. The shipped image is all zeros. READ (contents) / INFERRED (role). |
| 3 | `boot` | 16 | 64 | Kernel (Linux 6.1.141), device tree and resource image; no ramdisk node. READ. Not shown to be mounted. |
| 4 | `recovery` | 80 | 64 | Reserved recovery image. No package ships or selects it. READ (absence) / INFERRED (role). |
| 5 | `swap` | 144 | 4096 | Swap by name. Whether it is enabled is unresolved. |
| 6 | `rootfs` | 4240 | 7168 | Root filesystem `/`; the kernel's root argument names it by partition identifier, without a filesystem type or access mode. READ (argument) / INFERRED (binding). |
| 7 | `pi` | 11408 | 512 | `~pi`. INFERRED from the name and the 32-bit layout; no 64-bit mount line is shipped. |
| 8 | `oem` | 11920 | 1024 | `/oem` (vendor models, stitching tools and libraries). INFERRED; filesystem type unresolved. |
| 9 | `seestar` (`grow`) | 12944 | rest of the device | Internal image store, exFAT, at `/boot/Image`. INFERRED (see R16). |

32-bit (RV1126):

| # | Name | Start MiB | Size MiB | Role |
|---:|---|---:|---:|---|
| 1 | `uboot` | 8 | 4 | U-Boot image. READ. |
| 2 | `misc` | 12 | 4 | Boot-control block; not mounted. INFERRED. |
| 3 | `boot` | 16 | 64 | Kernel (4.19.111 modules), device tree and resource image; no ramdisk node. READ. |
| 4 | `recovery` | 80 | 32 | Reserved recovery image; nothing ships or selects it. READ (absence). |
| 5 | `pi` | 112 | 512 | `~pi`, ext4, mounted read-write. READ (S30 boot script). |
| 6 | `rootfs` | 624 | 5120 | `/`, ext4; the kernel argument requests it read-only. READ. |
| 7 | `swap` | 5744 | 2048 | Swap; the S30 boot script initialises and enables it. READ. |
| 8 | `seestar` (`grow`) | 7792 | rest of the device | Internal image store, exFAT, at `/boot/Image`. READ (S30 boot script). |

R15a. The two layouts differ in partition numbers, order and the presence of `oem`. A client or tool MUST NOT carry a partition number from one layout to the other. INFERRED (requirement).

R16. The image store is the last partition. The packaged boot scripts take the last eMMC partition; if it is not already mounted at `/boot/Image` they repair it as exFAT and mount it read-write, owned by the device user, at `/boot/Image`. On the S30 the boot script also formats it (label `Seestar`) when it lacks a usable filesystem. READ (scripts). That the 64-bit `seestar` partition is the one mounted there is INFERRED; no 64-bit mount line names it. `/boot/Image` is a data mount: it is not evidence that the `boot` partition is mounted at `/boot` (INFERRED). The image folders on that store are in [Files and album](../media/files-and-album.md).

R16a. The S30 boot script also mounts `pi` at `~pi` when it is missing from the mount table, and in that case first formats it as ext4 and restores it from a factory archive kept under `/etc/zwo`. READ. A failed mount of the home partition can therefore erase and restore it from the factory copy on the next boot (INFERRED). No 64-bit counterpart is shipped (READ, absence).

## Root filesystem mode

R17. Read-only root is a maintenance convention, not a protection boundary. READ for each step below, INFERRED for the conclusion.

- The 32-bit kernel argument requests root read-only. The 64-bit one requests no access mode.
- The package script checks whether root is mounted read-write. If not, it remounts root read-write with `sudo`. If that remount fails with a `bad option` error it runs `fsck.ext4 -y` on the root device and reboots.
- At the end the script remounts root read-only only if it did not find root read-write at entry. It does not record whether its own remount succeeded. A device that enters the update read-write stays read-write.
- Startup repair, timezone helpers and the Alpaca watchdog also remount root at times. On the RV1126BP the Alpaca watchdog leaves the mode as it is; on other boards it requests read-only.

A client MUST NOT treat a read-only root as a guarantee that installed system software cannot be replaced. INFERRED (requirement).

R17a. Only the 64-bit package script masks the `systemd-tmpfiles-clean` timer and service. It does not stop a cleanup that is already running. READ.

## Writable state

R18. Writable state lives in these places. READ (paths in scripts and configuration).

| Path | Contents |
|---|---|
| `~pi/ASIAIR/` | Application programs, libraries, scripts, configuration and the local OTA version manifest. |
| `~pi/.ZWO/` | Persistent application settings and calibration data. |
| `~pi/updater/` | Current and previous updater and mount-firmware logs. |
| `/tmp/zwo/` | Temporary work, logs and the legacy update work directory (`/tmp/zwo/update`; `/etc/zwo/update` on the S30 Plus class). |
| `/tmp/ota/` | Modular OTA staging. |
| `/tmp/www/`, `/tmp/samba/` | HTTP work directory (`/var/www` is made a link to it) and Samba runtime state copied from `~pi/samba`. |
| `/boot/Image/` | The image store (R16). |

Whether `/tmp` is a RAM filesystem, and so whether these work trees survive a reboot, is unresolved.

## Update channels

R19. Code reaches the device by these channels. READ unless marked.

| Channel | Trigger | What checks it | What it writes | Privilege |
|---|---|---|---|---|
| App-pushed firmware package ([legacy flow](index.md#legacy-upload-flow-begin_recv)) | The app uploads to the updater | Transfer MD5; package signature (RSA over SHA-1) | Runs the package's own install script, which writes everything in R20 and R21 | The script runs as `pi` (INFERRED) and calls `sudo` for root operations |
| Modular OTA ([OTA methods](index.md#ota-methods-firmware-975)) | The app, through the updater | Size and SHA-256, signed package, per-module identity and version checks ([OTA package handling](ota-package-handling.md)) | Each module's own `upgrade.sh`; no fixed path list confines it | As above. Which files 10.03 assigns to which module is unresolved. |
| Kernel and bootloader image | Inside the firmware package (R20) | Model and kernel build date; the image engine's own MD5 and read-back checks | `uboot` and `boot` partitions | `sudo` |
| Mount-controller firmware | Inside the firmware package | Version string differs from the controller's | Controller flash, by a separate programming helper; cached copy at `/etc/zwo/esptool/espfirmware/main.bin` | Helper runs as `pi`. Controller-side verification is unresolved. |
| 32-bit Debian packages | Inside the firmware package | APT on local `.deb` files, downgrades allowed | Package contents and maintainer scripts; APT may also pull dependencies from the device's configured sources (INFERRED) | Root |
| Alpaca self-update | A user action on the Alpaca web page | SHA-256 from the same server response; no signature | See [Alpaca self-update](alpaca-self-update.md) | `pi` (RV1126BP) or root (other boards) |
| Boot-time fallback | Missing application files, or a failed home mount (R16a) | None found | Factory archive and old-update script under `/etc/zwo` | Root steps through `sudo` |

R19a. Neither 10.03 updater program contains a download URL or links an HTTP client. No channel was found by which the updater fetches a package from the network on its own; the app upload is the established path. READ (bounded to the updater programs). The 32-bit image engine can download, but the package scripts pass it a local file. READ.

R19b. On one S50 Pro running 10.03, a `sudo -n` command run as `pi` succeeded without a password. OBSERVED 2026-12-01. Any code that runs as `pi` on such a device, through any channel above or through the control-stream `popen` method ([secure communication](../control/secure-communication.md)), can therefore run as root. INFERRED. Whether every model and firmware grants the same is unresolved.

## Kernel and bootloader image

R20. Each 10.03 `update.img` holds six items: a package manifest, the parameter block, the loader, `uboot`, `misc` and `boot`. None holds a `rootfs`, `pi`, `oem`, `recovery`, swap or image-store payload. READ. Firmware 10.03 has no full root-filesystem image; the root filesystem changes only by the file writes in R21. READ.

R20a. The package script writes the image with the image engine and a partition mask. READ.

- The engine shipped in the 32-bit package defines these selection bits:
  - loader `0x800000`
  - parameter `0x400000`
  - uboot `0x200000`
  - trust `0x100000`
  - boot `0x080000`
  - recovery `0x040000`
  - rootfs `0x020000`
  - oem `0x010000`
  - misc `0x000200`

  READ.
- Its help says loader and parameter are not upgradable by OTA. READ.
- So `0x280000` selects uboot and boot, and `0x080000` selects boot only. READ (32-bit engine).
- The 64-bit script passes `0x0280000`, the same value. The 64-bit engine is installed on the device, not shipped, so the same meaning there is INFERRED.
- With these masks the shipped 32-bit engine skips its recovery boot-control write, so `misc` is not written. READ (32-bit) / unresolved (64-bit).

R20b. The script writes the image only when the running kernel's build date (from `uname -v`) is at least 20200000 and strictly earlier than the model's cutoff, and the model's image file exists. READ. The gate compares kernel build dates, not firmware versions. Success is taken from the engine printing `rk ota success`. The cutoffs:

| Model | 9.31 | 9.75 | 10.03 | Mask |
|---|---|---|---|---|
| S30 Pro | 20260902 | 20260917 | 20261103 | `0x0280000` |
| S50 Pro | 20260811 | 20260923 | 20261103 | `0x0280000` |
| S30 Plus | 20260702 | 20260923 | 20261103 | `0x0280000` |
| S80 | none | none | none | no image; the script swaps the model's camera SDK library instead |
| S30, S50 (32-bit) | 20260730 | 20260730 | 20260730 | `0x280000`; the S50 `ext32k` variant has its own image |
| S30P (32-bit) | 20250826 | branch kept, no image shipped | branch kept, no image shipped | `0x080000` |

READ. A device whose kernel was built on or after the cutoff keeps its kernel and bootloader. INFERRED.

R20c. Kernel modules are replaced as files, separately from the image. 64-bit: `pwm_gpio.ko` under the running kernel's module tree (S30 Pro, S50 Pro) and `/lib/module/kmpp.ko` (S30 Pro; the singular `module` is literal). 32-bit S30 and S50: misc, camera, sensor, inertial, magnetometer and Wi-Fi driver modules under `/lib/modules/4.19.111`, plus a power-LED module under `/usr/lib/modules/4.19.111`. Changed modules trigger `depmod` and a reboot request. READ.

## Files the package writes

R21. The package installs selected files over `/` with `rsync`, without `--delete`. Files it does not ship are left in place; separate lists remove a few named files. READ. Destinations:

| Destination | What lands there | Build |
|---|---|---|
| `~pi/ASIAIR/bin/` | Imager, guider, updater, file server, BLE daemon, mount test tool, beeper, LED, crash handler and `exiv2` programs; daemon, update, shutdown, network, Bluetooth, Wi-Fi, timezone and log scripts; the crash-upload helper; a CA certificate | both (32-bit adds a Bluetooth stack server) |
| `~pi/ASIAIR/lib/` | Camera SDK, sensor, star detection and matching, and histogram libraries; 32-bit adds ONNX Runtime 1.14.1 and libyuv | both |
| `~pi/ASIAIR/` (other) | Configuration, sounds, catalogue data, logo | both |
| `/etc/zwo/Alpaca/` | The Alpaca server and its runtime pieces ([Alpaca self-update](alpaca-self-update.md)) | 64-bit by `rsync`; 32-bit by APT |
| `/oem/third/lib/`, `/oem/zwo/bin/`, `/oem/zwo/ai_model/`, `/oem/zwo/iqfiles/` | Cloud, feature and stitching libraries; panorama tools; neural-network models; camera tuning files | 64-bit |
| `/etc/iqfiles/`, `/etc/zwo/ai_model/`, `/etc/zwo/` | Camera tuning XML (including one S30 sensor file directly under `/etc/zwo`), models, boot-time file checker | 32-bit |
| `/usr/lib/` | FFmpeg libraries; Rockchip MPP; CFITSIO; the camera ISP library (`librkaiq.so`) | 64-bit |
| `/usr/lib/arm-linux-gnueabihf/`, `/usr/lib/` | FFmpeg libraries; libv4l; rsyslog plug-ins; NPU runtime (RKNN, OpenVX, GAL); S30 camera ISP library | 32-bit |
| `/usr/bin/` | `ffmpeg`, a constellation plotter; `pigz` (64-bit); a star-removal tool, `aplay`, NPU tools and possibly the image engine (32-bit) | both |
| `/usr/sbin/sshd` | OpenSSH daemon, with the old one kept as `sshd.old` (R22) | both |
| `/usr/libexec/` | OpenSSH `sshd-session` and `sshd-auth`; 32-bit adds `sftp-server` | both (R22) |
| `/usr/sbin/wpa_supplicant` | Wi-Fi client | 64-bit |
| `/sbin/wpa_supplicant`, `/sbin/hostapd` | Wi-Fi client and access point | 32-bit |
| `/etc/hostname`, `/etc/hosts` | Host name `SeeStar` and host entries | 64-bit |
| `/etc/systemd/system.conf`, `/usr/lib/systemd/system/zwo-rc-local.service` | 3-second stop and abort timeouts; a unit that runs `/etc/rc.local` as `pi` | 64-bit |
| `/etc/udev/99-lsm6dsv.rules` | Inertial sensor permissions. The path is outside `rules.d/`; whether udev loads it is unresolved | 64-bit |
| `/etc/default/dnsmasq` | One line uncommented | 64-bit |
| `/etc/dnsmasq.conf`, `/etc/dhcpcd.conf`, `/etc/nginx/nginx.conf`, `/etc/init.d/dnsmasq` | Network and web configuration and the dnsmasq start script (not the program) | 32-bit |
| `/etc/rc.local` | S30 boot script (R16, R16a) | 32-bit S30 |
| `/etc/init.d/S05NPU_init`, `S60NPU_init` | NPU start scripts | 32-bit |
| `/usr/share/zoneinfo/`, `/etc/timezone`, `/etc/localtime` | One added zone (both); the full tzdata package (32-bit) | both |
| rsyslog program, plug-ins, unit and configuration | From the rsyslog package; `busybox-syslogd` is removed first | 32-bit |
| `/etc/ld.so.cache` | Rebuilt by `ldconfig` | both |

R21a. Removals: both builds delete the x264 and x265 libraries; 32-bit also deletes `libpostproc`. Per-model lists on 32-bit remove obsolete tuning files, models, an old algorithm library and a system copy of ONNX Runtime. READ.

R22. SSH is replaced conditionally. READ.

- The script reads the installed daemon's version. If the version cannot be parsed, or the major version is 10 or later, the main daemon is left alone. It does not compare patch levels.
- Otherwise it keeps the old daemon as `sshd.old` (if none exists), installs OpenSSH 10.2p1 and reloads.
- On 32-bit the `sshd-session`, `sshd-auth` and `sftp-server` helpers are inside the same gate.
- On 64-bit `sshd-session` and `sshd-auth` arrive through the system-files `rsync` regardless of the gate.
- At startup, if no `sshd` process is running and `sshd.old` exists, the daemon script copies `sshd.old` back over `sshd` and starts it. The helpers are not rolled back.

A client MUST NOT infer the running SSH version from the firmware version. INFERRED (requirement).

## Component versions

R23. Versions of third-party components in the 10.03 packages, read from version strings, file names and ELF metadata. "Package" means the package ships a replacement. "No replacement shipped" means neither build's package contains one, so the installed copy is whatever the factory image (or an earlier package) put there. It does not mean no future package can replace it.

| Component | 64-bit | 32-bit | Replaced by 10.03 |
|---|---|---|---|
| OpenSSH | 10.2p1 | 10.2p1 | Package, gated (R22) |
| OpenSSL headers SSH was built against | 3.2.1 | 1.1.1h | Not a library; the system `libssl`/`libcrypto` are not replaced |
| wpa_supplicant | 2.10 (built against OpenSSL 3.2.1) | 2.8 (built against OpenSSL 1.1.1h) | Package |
| hostapd | not shipped | 2.8 | Package (32-bit) |
| FFmpeg | 4.4.4 (libavcodec 58.134) | 4.1.4 (libavcodec 58.35) | Package |
| Rockchip MPP | build of 2025-09-30 | not shipped | Package (64-bit) |
| Rockchip camera ISP (AIQ) | 6.0x31.0 | 1.0x67.3 (S30) | Package |
| RKNN runtime | not shipped (models only) | 1.7.5 | Package (32-bit) |
| ONNX Runtime | not shipped | 1.14.1 | Package (32-bit) |
| CFITSIO | 3.45 | not shipped | Package (64-bit) |
| Exiv2 | 0.27.6 | 0.28.2 | Package |
| pigz | 2.8 | not shipped | Package (64-bit) |
| rsyslog | not shipped | 8.1901.0-1+deb10u2 | Package (32-bit) |
| tzdata | one zone | 2024a-0+deb10u1 | Package |
| Alpaca server, .NET runtime | 1.3.4; runtime 8.0.29 declared, not shipped | 1.3.4; runtime 8.0.29 shipped | Package ([Alpaca self-update](alpaca-self-update.md)) |
| Mount-controller firmware | 2.3.9 | 2.3.9 | Separate programming path |
| Kernel | 6.1.141 | 4.19.111 | Image path, gated by date (R20b) |
| libc, dynamic loader, libstdc++ | — | — | No replacement shipped |
| System OpenSSL (`libssl`, `libcrypto`) | — | — | No replacement shipped |
| systemd, dbus | — | — | No replacement shipped (configuration only) |
| Samba, dnsmasq, nginx, busybox, Python | — | — | No replacement shipped (configuration and start scripts only) |

READ for the versions and for the absence of a replacement file. The 32-bit Alpaca runtime ships its own .NET OpenSSL shim; that is not a system OpenSSL. READ.

R23a. The base systems differ. The 32-bit packages are Debian 10 (buster) security builds, and the 32-bit programs need glibc 2.28-era symbols and OpenSSL 1.1. The 64-bit programs are built with Buildroot GCC 13.3. They need glibc 2.38 symbols, OpenSSL 3 and GLIBCXX 3.4.32, and the MPP library needs `libmvec` 2.40. READ (metadata). These are minimum needs of the shipped programs, not the installed libc or OpenSSL version. INFERRED: a Debian 10-compatible 32-bit base and a recent Buildroot 64-bit base. The installed distribution and library patch levels are unresolved.

R23b. The 32-bit APT step can install or upgrade dependencies of the shipped packages; for example, rsyslog requires libc6 2.28 or later and libsystemd0. Earlier packages may also have replaced files. The absence of a replacement in 10.03 therefore does not by itself fix a component's installed version. INFERRED.

R23c. Between 9.75 and 10.03 the OpenSSH daemons, both Wi-Fi binaries, the 64-bit CFITSIO and MPP, and the 32-bit RKNN runtime are byte-identical. The 64-bit kernel images and the Alpaca server change. OpenSSH 10.2p1 with the same major-version gate already shipped in 9.31. READ.

## Open questions

- The 64-bit mount table: which partitions back `~pi`, `/oem` and `/boot/Image`, the root mount options in normal use, and whether `/tmp` is in RAM. unresolved; read-only `findmnt` and `lsblk` on a device would settle it.
- The installed 64-bit image engine's mask meaning and boot-control behaviour. unresolved.
- Installed versions of the components with no shipped replacement (R23), on each model. unresolved; reading `/etc/os-release` and installed package or file metadata would settle it.
- How far `pi`'s passwordless `sudo` extends across models and firmware (R19b). unresolved.
- Mount-controller firmware verification and rollback policy. unresolved.
- Contents of the factory fallback archive and old-update script under `/etc/zwo`. unresolved.
