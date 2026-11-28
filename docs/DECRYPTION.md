# `/data` decryption on X6873 — diagnosis, not a promise

Status: **not verified on hardware.** The recovery ramdisk now contains the
experimental Trustonic KeyMint AIDL 3.0 payload from the pinned Yayaya bundle.
This document records remaining integration gaps and the TEE caveat.

## What the image actually contains

The RECOVERY fragment built from this tree contains:

| Present | Remaining gaps / unknowns |
|---|---|
| KeyMint AIDL 3.0, Gatekeeper, Trustonic TEE services and `.so` payload from Yayaya | runtime loading and TEE access are unverified |
| vendor init configs, VINTF fragments, `.drbin` and `.tlbin` registry files | `.tabin` files are excluded from recovery image due to size |
| `init.recovery.mt6897.rc`, `fstab.mt6897`, `recovery.fstab`, touch/haptic modules | SELinux labels/policy and first-boot service ordering need hardware validation |
| TWRP itself, compiled with `TW_INCLUDE_CRYPTO` | TWRP's HIDL-only keymaster version discovery does not recognize AIDL KeyMint |
| (from stock PLATFORM, untouched) the vendor kernel modules | TEE may reject keys under custom recovery root-of-trust |

`TW_INCLUDE_CRYPTO := true` builds TWRP's **client** side. The recovery tree now
also stages the Trustonic KeyMint/TEE server payload from `Yayaya`, but presence
of binaries alone does not prove init, VINTF, SELinux, binder registration, or
TEE calls work in recovery.

## Why TWRP cannot simply borrow the one in `/vendor`

`TWPartitionManager::Process_Keymaster_Version()` (partitionmanager.cpp:218-266,
identical in android-12.1 and android-14.1) resolves the HAL version like this:

1. `TWFunc::Get_Service_From_Manifest("/vendor", "android.hardware.keymaster", ver)`
   — a **HIDL** name, read from `/vendor/etc/vintf/manifest.xml`.
2. otherwise the `keymaster_ver` property.
3. otherwise a manifest inside the ramdisk.

On an Android 14 launch device the crypto HAL is normally
`android.hardware.security.keymint` (AIDL), so step 1 finds nothing. Even when a
device still ships HIDL keymaster, TWRP only *identifies* the version; it does
not start the service. In normal Android boot the HAL is started by init from
`/vendor/etc/init` during first stage, long before `/vendor` (a logical
partition inside `super`) is mounted by TWRP. Recovery never reaches that point.

Two consequences:

- Decryption needs the HAL **inside the recovery ramdisk**, so recovery's own
  init parses its `.rc` and starts it.
- Filling `/data/unencrypted` is not enough. The metadata key lives in
  `/metadata/vold/metadata_encryption` and is unwrapped by that HAL, which needs
  the TEE underneath it.

## Payload and remaining work

The pinned build payload is staged under `recovery/root/vendor/...` by
`.github/workflows/build.yml`, and `TARGET_RECOVERY_DEVICE_DIRS` copies the whole
`recovery/root` tree into the RECOVERY fragment. It supplies the service
binaries, Trustonic libraries, init configs, VINTF manifests, and the bundle's
available `.drbin` / `.tlbin` registry files. `.tabin` files are omitted because they add tens of MiB
and are not referenced by the KeyMint service startup recipe. The `trustonic.rc`
recipe references several `.drbin` files absent from the bundle; the workflow
reports those as warnings, while requiring the `020f...drbin` utility trustlet.

TWRP's `Process_Keymaster_Version()` still searches for HIDL
`android.hardware.keymaster`; carrying the AIDL KeyMint manifest does not make
that lookup AIDL-aware. The supplied service payload therefore needs runtime
testing, including `keymaster_ver`/decrypt integration, service startup, SELinux
labels, and TEE access. These are not proven by a successful compile.

Infinix's own open-source portal
(<https://opensource.dev.infinixmobility.com/>) does not change this. For this
SoC it publishes exactly two GPL kernel tarballs —
`android15_kernel_common_mt6897.tar.gz` (217 MB) and
`android15_kernel_modules_and_devicetree_mt6897.tar.gz` (1.66 GB). Those are the
kernel, its modules and the device tree, i.e. the same material the prebuilt
kernel repository already supplies. Vendor HALs and their libraries are not
published there, and the keymaster/KeyMint stack needed above is a vendor HAL.

## The blocker that may outlive all of that

FBE keys on Android 13/14 are bound to the TEE root of trust established during
verified boot. When a different boot image runs, the TEE may refuse to release
the key no matter how complete the ramdisk is. The public MT6897 (Dimensity
8300-Ultra, same SoC family as this device) tree for Xiaomi `degas` reports
exactly this, and reports decryption as not working for that reason:
<https://github.com/Advnirr/twrp_device_xiaomi_degas>

So the honest expectation is: bundled stack may enable decryption, but success
is not guaranteed on this platform.

## What was fixed here anyway

`recovery.fstab` had two flags that made the *visible* symptom worse and were
wrong regardless of whether decryption ever works:

- `length=2147483648` — TWRP uses `Length` as the authoritative size
  (`Block_Count = Length / 1024`, partition.cpp:2056-2067), so `/data` was
  reported as a 2 GiB partition.
- `wrappedkey` — claims hardware-wrapped keys, which the stock fstab does not
  use.

Both are gone; `fileencryption` now matches stock byte for byte, including
`+inlinecrypt_optimized`.

## How to confirm the diagnosis on a booted recovery

```bash
adb shell dmesg | grep -i -E 'keymaster|keymint|keystore'
adb shell getprop | grep -i -E 'keymaster|crypto'
adb shell 'ls -l /vendor/etc/vintf/manifest.xml; grep -o "android.hardware[.a-z]*key[a-z]*" /vendor/etc/vintf/manifest.xml'
```

- `keymaster_ver` empty plus no HIDL `android.hardware.keymaster` entry
  confirms step 1 of the version discovery fails.
- `Unable to decrypt metadata encryption` in the TWRP log is the metadata key
  never being unwrapped — the HAL is missing, not the flags.
