[**JPN**](https://github.com/Extr3m4R4710/oriole-kali_nethunter-los/blob/main/README.jpn.md) | **ENG**

# oriole-kali_nethunter

This kernel is based on and builds upon [RishiRats](https://github.com/RishiRats)' prior research for the [Pixel 6a](https://github.com/RishiRats/bluejay-kali_nethunter).<br>
I would also like to thank [fillwithjoy1](https://github.com/fillwithjoy1)'s [research](https://github.com/fillwithjoy1/pixel-6-kernel), which provided the earliest foothold, as well as OpenCode, which assisted me throughout the process.

### Prior research referenced
- RishiRats/bluejay-kali_nethunter
  - https://github.com/RishiRats/bluejay-kali_nethunter
- fillwithjoy1/pixel-6-kernel
  - https://github.com/fillwithjoy1/pixel-6-kernel

A complete Kali NetHunter kernel package for **Google Pixel 6 (oriole)** / **LineageOS 23.2 (Android 16)**

- **Kernel:** `6.1.145-android14-11-gedaaac4d5c85-ab16017558` (GKI 2.0)
- **Base:** LineageOS 23.2 kernel (Kleaf/Bazel)
- **Verified environment:** LineageOS 23.2 `23.2-20261005-NIGHTLY-oriole` + Magisk 30.7

## Key Points of the Configuration

The stock Pixel 6 GKI kernel `Image` is **byte-for-byte identical** to the NetHunter version.

```bash
test_dd >>> dd if=../output/boot.img bs=1 skip=8 count=4 | od -An -tu4
4+0 records in
4+0 records out
4 bytes copied, 8.1485e-05 s, 49.1 kB/s
   16567105
test_dd >>> dd if=../nethunter-kernel-oriole-fastboot-20261208-143025/boot.img bs=1 skip=8 count=4 | od -An -tu4
4+0 records in
4+0 records out
4 bytes copied, 7.6004e-05 s, 52.6 kB/s
   16567105
test_dd >>> dd if=../output/boot.img of=kern_A bs=4096 skip=1 count=$((16567105/4096+1))
4045+0 records in
4045+0 records out
16568320 bytes (17 MB, 16 MiB) copied, 0.0151534 s, 1.1 GB/s
test_dd >>> dd if=../nethunter-kernel-oriole-fastboot-20261208-143025/boot.img of=kern_B bs=4096 skip=1 count=$((16567105/4096+1))
4045+0 records in
4045+0 records out
16568320 bytes (17 MB, 16 MiB) copied, 0.051136 s, 324 MB/s
test_dd >>> lz4 -d kern_A Image_A
Decompressed : 8 MiB  Stream followed by undecodable data at position 16567113
kern_A                         : decoded 35498496 bytes
test_dd >>> lz4 -d kern_B Image_B
Decompressed : 8 MiB  Stream followed by undecodable data at position 16567113
kern_B                         : decoded 35498496 bytes
test_dd >>> ls -lha
Permissions Size User Date Modified Name
.rw-------   35M rvik  9 Dec 09:16  Image_A
.rw-------   35M rvik  9 Dec 09:16  Image_B
.rw-r--r--   17M rvik  9 Dec 09:16  kern_A
.rw-r--r--   17M rvik  9 Dec 09:16  kern_B
test_dd >>> cmp Image_A Image_B
test_dd >>>
```

In other words, NetHunter's added functionality is realized not by modifying the kernel itself, but through the following two components:

1. **External Wi-Fi modules** (inside `vendor_dlkm.img`) — `ath9k_htc` / `rtl8xxxu`
2. **USB HID userspace** (`magisk-module/`) — creates `/dev/hidg0` on every boot

The HID core (`CONFIG_USB_CONFIGFS_F_HID`, `CONFIG_CONFIGFS_FS`) is already built into the stock kernel.

## Features

| Feature | Status |
|:---:|:---:|
| USB HID keyboard (`/dev/hidg0`) | [+] Enabled via Magisk module |
| Rucky / NetHunter HID attacks | [+] |
| External Wi-Fi — Atheros AR9271 (`ath9k_htc`) | [+] Modules included (loading verified on real hardware) |
| External Wi-Fi — Realtek RTL8xxxU (`rtl8xxxu`) | [+] Modules included (loading verified on real hardware) |
| chroot / Metasploit | [+] |
| Stock LineageOS functionality | [+] Preserved |

## Requirements

- Google Pixel 6 (`oriole`)
- LineageOS 23.2 (Android 16)
- Unlocked bootloader
- `adb` / `fastboot` on the PC side

> **Note:** The kernel version must match the ROM. Before flashing, verify that your `uname -a` series (`6.1.145-android14-11-...`) matches this image.
> A version mismatch will result in a Google logo bootloop, which may in some cases propagate to both slots.

## Files

| File | Contents |
|:---:|:---:|
| `Image` | Extracted (uncompressed) kernel (35,498,496 B) |
| `flash_files/patched_boot.img` | Kernel + Magisk-patched boot image |
| `flash_files/dtbo.img` | Device Tree Overlay |
| `flash_files/vendor_dlkm.img` | Additional kernel modules (Wi-Fi, etc.) |
| `modules/system_root/lib/modules/*.ko` | Standalone Wi-Fi modules (5 files) |
| `magisk-module/nethunter-hid-oriole-fix.zip` | Magisk module that enables `/dev/hidg0` |

## Installation

> The Pixel 6 uses a dynamic partition layout. `vendor_dlkm` can only be flashed via **fastbootd**.

### 1 - Flashing the partitions

```bash
adb reboot fastboot          # Enter fastbootd
fastboot flash vendor_dlkm vendor_dlkm.img
fastboot reboot bootloader
fastboot flash boot --slot=all patched_boot.img
fastboot flash dtbo dtbo.img
fastboot reboot
```

- Since this is an A/B device, `--slot=all` is recommended for `boot`.
- `dtbo.img` is identical to the DTB inside the device's `vendor_boot`, so it can safely be omitted.

### 2 - Installing Magisk

1. Get the APK from [Magisk Releases](https://github.com/topjohnwu/Magisk/releases)
2. Magisk app -> **Install** -> **Direct Install**
3. Reboot

### 3 - Uploading the repository's magisk-module to the device
1. `git clone https://github.com/Extr3m4R4710/oriole-kali_nethunter-los`
2. `cd magisk-module && wget https://kali.download/nethunter-images/kali-2026.3/kali-nethunter-2026.3-generic-arm64-minimal.zip`
3. `adb push ./magisk-module/ /sdcard/Download`

### 4 - Installing the HID module

1. Open Magisk
2. Magisk -> **Modules** -> **Install from storage**
3. Select `oriole-nethunter-hid-fix.zip` from the `magisk-module` folder in Download
4. Reboot -> verify that `/dev/hidg0` has been created

```bash
su -c 'ls -l /dev/hidg0'
```

### 5 - Installing the NetHunter suite

1. Open Magisk
2. Magisk -> **Modules** -> **Install from storage**
3. Likewise, select `kali-nethunter-*-generic-arm64-minimal.zip` from the `magisk-module` folder
4. Reboot

Happy Hacking.

### Future plans
- Publish the NetHunter GKI Kernel Builder

## Credits

- [Kali NetHunter](https://www.kali.org/docs/nethunter/)
- [LineageOS](https://lineageos.org/) kernel sources
- [Magisk](https://github.com/topjohnwu/Magisk) by topjohnwu
- bluejay implementation: [RishiRats/bluejay-kali_nethunter](https://github.com/RishiRats/bluejay-kali_nethunter)
- Kernel module flag enablement and quick guide: [fillwithjoy1/pixel-6-kernel](https://github.com/fillwithjoy1/pixel-6-kernel)
