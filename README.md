# Can the vivo X200s (V2458A / PD2415M) Be Rooted? A Failed Real-Device Attempt

> **Test date:** 2026-12-25
> **Device:** vivo X200s, model V2458A, product PD2415M, MediaTek MT6991 / Dimensity 9400 series
> **Bottom line:** On the firmware tested, using the public tools acquired for this experiment, **we did not obtain root, and no kernel privilege-escalation chain was started.** This does **not** mean the device can never be rooted. It means that, as of the test date, the public LSPrivilege pre-release and the MediaTek PreLoader route did not work on this build.

## 1. TL;DR

| Item | Observed result |
|---|---|
| Bootloader | `ro.boot.flash.locked=1`, `ro.boot.verifiedbootstate=green` |
| Android / security patch | Android 16 / `2026-09-01` |
| Kernel | `6.6.127-android15-8-g3b723d0e8507-abogki558077879-4k` |
| SELinux | `Enforcing` |
| ADB identity | `uid=2000(shell)` — not root |
| MediaTek route | Handshake succeeded and the chip identified itself as `MT6991 / HW code 0x1357 / subcode 0x8A00`. The bundled DA loaders did not support `0x1357`, and the watchdog-register command failed. No DA was uploaded and no partition was written. |
| LSPrivilege, default state | **Not supported: no matching kernel configuration found** |
| In-app “Force attack test” enabled | Tapping Run still reported “No configuration matching this device’s kernel was found”; no privilege escalation started |
| Risk experiment: importing a modified DirtyWrap strategy without its prerequisite gate | The app displayed “Strategies: Auto (1 available)”, but Run reported **“Invalid configuration parameters. Fix the red-marked fields first.”** Nothing was started |
| Final root status | **No root obtained.** The test APK and temporary files were removed; the phone booted normally. |

## 2. Test Device and Stock Environment

After the phone had been restored to Android, the following read-only ADB properties were collected:

```text
MODEL=V2458A
PRODUCT=PD2415
FINGERPRINT=vivo/PD2415M/PD2415:16/BP2A.250605.031.A3_V000L1/compiler261012170621:user/release-keys
DISPLAY=PD2458D_A_16.1.13.1.W10
VIVO=16.0
PATCH=2026-09-01
UNLOCK=1
VERIFY=green
ABI=arm64-v8a
KERNEL=6.6.127-android15-8-g3b723d0e8507-abogki558077879-4k
UID=uid=2000(shell)
SELINUX=Enforcing
```

The device identifies itself as `vivo X200s`, and LSPrivilege’s main screen reported the same device name and kernel string. `DISPLAY` and `FINGERPRINT` contain different product codes; both are reproduced exactly as observed, without attempting to explain the OEM naming.

## 3. Route 1: MediaTek PreLoader and mtkclient

### 3.1 Attempt

The original goal was privileged access to plaintext loopback traffic from a local application. The phone was unrooted and the app was not debuggable, so ordinary passive capture exposed only TLS ciphertext. We first tried the MediaTek low-level entry point.

After `adb reboot edl`, Windows briefly enumerated:

```text
USB\VID_0E8D&PID_2000
USB Serial Device (COM8)
```

Because pyusb did not have a usable WinUSB backend on this Windows host, mtkclient was eventually driven through its USB CDC serial mode on `COM8`. The raw tool log is preserved in [`evidence/mtkclient-handshake-attempt.log`](evidence/mtkclient-handshake-attempt.log). The key output was:

```text
Port - Detected 0xe8d:0x2000 device at: COM8
Port - Handshake successful.
Preloader - CPU: MT6991(Dimensity 9400 Ultra)
Preloader - HW code: 0x1357
Preloader - HW subcode: 0x8a00
Preloader - HW Ver: 0xca01
Preloader - SW Ver: 0x1
DaHandler - Device is unprotected.
DaHandler - Device is in Preloader-Mode.
```

This was the closest the experiment came to the low-level boot chain. It failed immediately afterward:

```text
Preloader - Disabling Watchdog...
Preloader - [LIB]: Error on da_write32, addr 0x1c010000, send cmd
Preloader - [LIB]: Received wrong SetReg_DisableWatchDogTimer response
Preloader - [LIB]: No da_loader config set up
DAXML
DAXML - [LIB]: No valid da loader found... aborting.
DaHandler
DaHandler - [LIB]: Failed to upload da.
```

### 3.2 Why We Stopped Here

We parsed each DA file shipped with the mtkclient source tree. None of `MTK_DA_V5.bin`, `MTK_DA_V6.bin`, or the `MTK_AllInOne_DA_*.bin` files contained an entry for the MT6991 code `0x1357`. The tool recognized the SoC and printed the correct identifiers, but it had no compatible Download Agent to upload, so the later commands could not run.

`Device is unprotected` also **does not mean unlocked or rooted**. It describes only the state observed during the PreLoader handshake and is not evidence that Secure Boot was bypassed.

### 3.3 The Black-Screen Incident

While trying to leave PreLoader, the phone briefly went completely black and ADB disappeared from the host. No storage partition had been written, no `boot`/`vbmeta` image had been flashed, and `userdata` had not been wiped. The phone was subsequently restored to a normal boot, and ADB and battery readings were normal again. We rechecked `BOOT=1` and the unrooted state after testing had finished. This incident is why the PreLoader route should not be treated as a casual operation on a daily-driver phone.

## 4. Route 2: LSPrivilege Temporary Kernel Privilege Escalation

### 4.1 Source and Integrity

The tool came from the open-source [LSPosed/LSPrivilege](https://github.com/LSPosed/LSPrivilege) project and its [pre-release page](https://github.com/LSPosed/LSPrivilege/releases/tag/pre-release).

Files acquired for this test:

| File | Size | SHA-256 |
|---|---:|---|
| `LSPrivilege-release.apk` | 3,067,107 B | `4d6a38cbf7ed29e88373a4920428972f902330687dd57efd2466bf64ee3cac35` |
| `LSPrivilege-kernel-profiles.zip` | 98,658 B | `5e0397994203ecf1c557a8c272a2d94ccfeef9233ee0f15109acf71f64442e1a` |
| `lsprivilege` (native CLI) | 322,336 B | `17d72583ac58c00fd3557930223456ee5139487912c15578c9c2d0b3811f8bf9` |

All three local SHA-256 hashes matched the release’s `sha256sum.txt`. The original is kept in [`evidence/LSPrivilege-official-sha256sum.txt`](evidence/LSPrivilege-official-sha256sum.txt).

APK metadata:

```text
package: org.lsposed.lsprivilege
versionCode: 632
versionName: 1.2
primaryCpuAbi: arm64-v8a
Signature scheme: APK Signature Scheme v3
Signer DN: C=5, ST=4, L=3, O=2, OU=1, CN=YuKongA
Certificate SHA-256: a997df357d1e3a42d3d68f6a2797e3ecec79b21c8972cafc1834c5386920d428
```

The APK installed normally with `adb install -r -g`. Every test below used this official APK. It was not repackaged or modified, and nothing was written to any system partition.

### 4.2 Default State: Explicitly Unsupported

On first launch, the app displayed:

```text
LSPrivilege
Unsupported
No matching kernel configuration found

Device
vivo X200s

Chip
Mediatek MT6991

Kernel
6.6.127-android15-8-g3b723d0e8507-abogki558077879-4k
```

![LSPrivilege default state: unsupported](assets/01-official-unsupported.png)

The reason is not merely that the kernel versions both begin with `6.6.127`. The only `6.6.127` profile among the 88 profiles in the release belongs to a Motorola Edge 40 and has different commit and build identifiers. The current source we inspected also had no profile for this exact vivo `uname -r`.

For its CVE-2026-43499 backend, the project requires an **exact `uname -r` match**. Applying Motorola offsets to a vivo kernel is not an acceptable experiment, so no profile from another device was forced in.

### 4.3 The Built-In “Force Attack Test” Still Cannot Run

Under **Advanced options**, we enabled the app’s own setting:

```text
Force attack test
Bypass a loaded KernelSU/APatch manager and run the attack directly; discard the root child afterwards
```

Debug-log export and kernel-log export were also enabled.

![Force attack test in Advanced options](assets/02-advanced-force-test.png)

Back on the main screen, the Run button was unavailable. Tapping it produced:

```text
No configuration matching this device's kernel was found.
Go to Configuration parameters to import or adjust one.
```

![Default rejection: no matching kernel configuration](assets/03-official-run-blocked.png)

The current source confirms that **Force attack test only affects whether an already-runnable profile bypasses a loaded root manager**. It cannot invent missing kernel offsets and does not bypass the `kernelSupported` check.

### 4.4 Why the Experimental DirtyWrap Backend Was Also Rejected

The official APK contains an experimental `dirtywrap-default.conf` and `dirtywrap-android15-6.6.ko`. An excerpt of the strategy is:

```hocon
pipeline {
  frontend = "umh_forward"
  backend = "cve_2026_145930"
}
requires = [ "ktls_enabled" ]
match {
  kernels = [
    { kmi = "android15-6.6", max = "6.6.164" }
  ]
}
```

Although `6.6.127 <= 6.6.164` falls inside the version range, a candidate must also satisfy `requires`. The main screen showed no generic strategy, indicating that the `ktls_enabled` probe was not satisfied.

The app probes kTLS by creating a TCP socket and calling `setsockopt(IPPROTO_TCP, TCP_ULP, "tls")`; this is not a kernel-version-only check. From the shell, the relevant `/proc/modules` entry we could see was:

```text
vr 36864 0 [permanent], Live ...
```

No `tls` module appeared in `/proc/modules`. The source documentation lists loaded/enabled kTLS, `CONFIG_KPROBES`, `CONFIG_SECURITY_SELINUX_DEVELOP`, `CONFIG_RANDSTRUCT_NONE`, non-enforced module signatures, specific SELinux transitions, and an enabled log buffer among DirtyWrap’s prerequisites. Tapping “Force attack test” cannot create those conditions.

### 4.5 Our Additional Risk Experiment: Importing a Modified Strategy

To answer the question “what if the unverified path is actually tried?”, we went beyond the greyed-out button with the following **unofficial, explicitly unsupported** test:

1. We copied the official `dirtywrap-default.conf`.
2. We changed `requires = [ "ktls_enabled" ]` to an empty `requires = [ ]`.
3. We changed the `id`, title, and a timeout parameter, and associated the strategy with this device’s exact kernel release.
4. We pushed the test file to the phone’s `Download` directory and imported it manually through **Advanced options → Parameter configuration → Load configuration → Import offsets.conf (v2)**.
5. With **Force attack test** enabled, we tried Run.

The first variant omitted a `release` field and the app reported “Offsets already present (built-in)”, because this release’s importer only treats entries with a non-empty `release` as user profiles. The final, release-tagged variant was accepted:

```text
Import result
Offsets imported
```

The main screen then changed from “Unsupported” to:

```text
Strategies
Auto (1 available)
```

The only listed strategy was `X200s forced DirtyWrap preflight (UNSUPPORTED experiment)`.

![The sole forced experimental strategy after import](assets/04-forced-strategy-imported.png)

This shows that the import itself was accepted. “1 available” is only a candidate after bypassing the front-end matching gate; it is **not** a support statement.

Tapping Run immediately produced:

```text
Invalid configuration parameters. Fix the red-marked fields first.
```

![The experimental strategy is stopped by parameter validation](assets/05-forced-validation-block.png)

No execution log panel appeared, and no new `/sdcard/Download/lsprivilege-debug-log` directory was created. The ADB process list contained only the app process `org.lsposed.lsprivilege`; no native `lsprivilege` child process was observed. In other words, the attempt was stopped in the app’s parameter-validation layer and did not reach any of `preflight`, `patch_helper`, `patch_module`, `patch_hook`, `trigger`, or later steps. There was certainly no root output.

The current project source explains why: DirtyWrap’s validator still mandates the `ktls_enabled` declaration. Removing it can get past part of the matching logic, but necessarily fails profile validation. This is an intentional gate, not a bug that a changed title can bypass. Going further would require the real device to meet the kTLS and other prerequisites, or the maintainers to adapt the exploit to this generation of vivo protections. Editing the text file is not enough.

The modified configuration is retained only as a record of the failed experiment: [`evidence/dirtywrap-x200s-forced.conf.txt`](evidence/dirtywrap-x200s-forced.conf.txt). It is not recommended for a daily-driver phone.

### 4.6 Native CLI Attempt

The official native CLI `lsprivilege` was also pushed to `/data/local/tmp` for inspection. Its usage is limited to:

```text
usage: /data/local/tmp/lsprivilege [--lsprivilege-app-call | --load-prebuilt-profile <bin>] [--dump-kernel-log <dir>] [--force-attack] [--enable-status-record]
```

Invoking it with `--force-attack` but no entry point was rejected:

```text
[!] no entrypoint: pass --lsprivilege-app-call or --load-prebuilt-profile <bin>
```

Without a prebuilt profile, the CLI cannot start the chain by itself. The full help output is in [`evidence/lsprivilege-cli-help.txt`](evidence/lsprivilege-cli-help.txt).

## 5. Final State and Cleanup

- **Root was not obtained.** Final `id -u` remained `2000`, and SELinux remained `Enforcing`.
- The bootloader was not unlocked; `ro.boot.flash.locked` remained `1`.
- LSPrivilege never started its kernel chain. KernelSU/APatch were not loaded, and neither `boot` nor `vbmeta` was written.
- `org.lsposed.lsprivilege` was uninstalled. The CLI pushed to `/data/local/tmp` and the experimental configuration files in `Download` were deleted.
- The phone booted normally after testing; battery was approximately 50% at the end.

## 6. So Can the X200s Be Rooted?

Based on this real-device test, the accurate statement is:

> **This vivo X200s running Android 16 with the 2026-09-01 security patch and kernel `6.6.127-android15-8-g3b723d0e8507-abogki558077879-4k` was not rooted by the official LSPrivilege v1.2 pre-release. The public mtkclient package also could not proceed because it lacked a signed DA for MT6991.**

This failed experiment does **not** establish that:

- MT6991 can never be rooted;
- `Device is unprotected` means success;
- forcing an unsupported configuration into the app makes it usable;
- changing a version string or applying another device’s offsets is valid or safe.

To change the conclusion to “root is possible,” at least one new piece of evidence would be needed: a working profile for this exact kernel that accounts for vivo protections such as `vr.ko` and `hooks_defend.ko`; a DirtyWrap build that passes every prerequisite and preflight check; or a commercial tool whose vendor confirms support for this firmware and which succeeds on the actual device. We did not obtain any such evidence.

## 7. Reproduction Clues and Verification Files

Key output summary:

```text
Default main screen: Unsupported / No matching kernel configuration found
Force-attack toggle: No configuration matching this device's kernel was found...
Forced import: Offsets imported; one candidate shown
Forced Run: Invalid configuration parameters. Fix the red-marked fields first.
Result: native privilege escalation never started; no root obtained
```

This repository contains the screenshots and raw output excerpts; [`SHA256SUMS.txt`](SHA256SUMS.txt) records the SHA-256 of every file. The screenshots came from the real connected phone display. Only LSPrivilege screens were included; unrelated file-picker screens were omitted. No synthetic screenshots were used.

> **Disclosure:** This is a record of an offline security test on the author’s own device and a reproducible failure. Firmware, security patches, and kernel build identifiers vary widely. Do not apply these experimental settings to other devices or primary phones.
