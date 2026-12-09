JPN| [**ENG**](https://github.com/Extr3m4R4710/oriole-kali_nethunter-los/blob/main/README.md) 
# oriole-kali_nethunter

このカーネルは[RishiRats](https://github.com/RishiRats)の[Pixel 6aの先行研究を参考および踏襲](https://github.com/RishiRats/bluejay-kali_nethunter)したものです。<br>
また最初期の足がかりを提供していただいた[fillwithjoy1](https://github.com/fillwithjoy1)の[研究](https://github.com/fillwithjoy1/pixel-6-kernel)と助手として私をアシストしてくれたOpenCodeにも感謝したい

### 参考とした先行研究
- RishiRats/bluejay-kali_nethunter
  - https://github.com/RishiRats/bluejay-kali_nethunter
- fillwithjoy1/pixel-6-kernel
  - https://github.com/fillwithjoy1/pixel-6-kernel

**Google Pixel 6 (oriole)** / **LineageOS 23.2(Android 16)** 向け Kali NetHunterカーネル一式

- **カーネル:** `6.1.145-android14-11-gedaaac4d5c85-ab16017558`(GKI 2.0)
- **ベース:** LineageOS 23.2 カーネル(Kleaf/Bazel)
- **確認環境:** LineageOS 23.2 `23.2-20261005-NIGHTLY-oriole` + Magisk 30.7

## 構成の要点

Pixel 6の純正GKIカーネル`Image`は、NetHunter版とバイト単位で**同一**です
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
つまりNetHunterの追加機能はカーネル本体の改変ではなく、次の2つで実現しています。

1. **外部 WiFiモジュール** (`vendor_dlkm.img` 内) — `ath9k_htc` / `rtl8xxxu`
2. **USB HIDユーザー空間** (`magisk-module/`) — `/dev/hidg0` を毎回の起動時に作成

HID 本体(`CONFIG_USB_CONFIGFS_F_HID`, `CONFIG_CONFIGFS_FS`)は純正カーネルに既に組み込まれています。

## 機能

| 機能 | 状態 |
|:---:|:---:|
| USB HID キーボード (`/dev/hidg0`) | [+] Magisk モジュールで有効化 |
| Rucky / NetHunter HID 攻撃 | [+] |
| 外部 WiFi — Atheros AR9271 (`ath9k_htc`) | [+] モジュール同梱（実機でロード確認済み） |
| 外部 WiFi — Realtek RTL8xxxU (`rtl8xxxu`) | [+] モジュール同梱（実機でロード確認済み） |
| chroot / Metasploit | [+] |
| 純正 LineageOS の機能 | [+] 維持 |

## 必要環境

- Google Pixel 6 (`oriole`)
- LineageOS 23.2 (Android 16)
- ブートローダー アンロック済み
- PC 側に `adb` / `fastboot`

> **Note:** カーネルの版を ROM と一致させること。`uname -a` の系列
> (`6.1.145-android14-11-...`) がこのイメージと一致しているか焼く前に確認してください。
> 版がずれると Google ロゴループになり、両スロットに波及する場合があります。

## ファイル

| ファイル | 内容 |
|:---:|:---:|
| `Image` | 展開済みカーネル (35,498,496 B) |
| `flash_files/patched_boot.img` | カーネル + Magisk パッチ済み boot |
| `flash_files/dtbo.img` | Device Tree Overlay |
| `flash_files/vendor_dlkm.img` | 追加カーネルモジュール (WiFi 等) |
| `modules/system_root/lib/modules/*.ko` | WiFi モジュール単体 (5 個) |
| `magisk-module/nethunter-hid-oriole-fix.zip` | `/dev/hidg0` を有効化する Magisk モジュール |

## インストール

> Pixel 6 はダイナミックパーティション構成です。`vendor_dlkm` は **fastbootd** でのみ書き込みできます。

### 1 - パーティションへの書き込み

```bash
adb reboot fastboot          # fastbootd に入る
fastboot flash vendor_dlkm vendor_dlkm.img
fastboot reboot bootloader
fastboot flash boot --slot=all patched_boot.img
fastboot flash dtbo dtbo.img
fastboot reboot
```

- `boot` は A/B 機なので `--slot=all` を推奨。
- `dtbo.img` は実機の `vendor_boot` 内 DTB と同一なので、省略しても支障ありません。

### 2 - Magisk の導入

1. [Magisk Releases](https://github.com/topjohnwu/Magisk/releases) から APK を入手
2. Magisk アプリ -> **インストール** -> **直接インストール**
3. 再起動

### 3 - リポジトリのmagisk-moduleを端末へアップロード
1. `git clone https://github.com/Extr3m4R4710/oriole-kali_nethunter-los`
2. `cd magisk-module && wget https://kali.download/nethunter-images/kali-2026.3/kali-nethunter-2026.3-generic-arm64-minimal.zip`
3. `adb push ./magisk-module/ /sdcard/Download`

### 4 - HID モジュールの導入

1. Magiskを開く
2. Magisk -> **モジュール** -> **ストレージからインストール
3. ダウンロード内のmagisk-moduleからoriole-nethunter-hid-fix.zipを選択
4. 再起動 -> `/dev/hidg0` が作成されることを確認

```bash
su -c 'ls -l /dev/hidg0'
```

### 5 - NetHunter スイートの導入

1. Magiskを開く
2. Magisk -> **モジュール** -> **ストレージからインストール**
3. 同じくmagisk-moduleから`kali-nethunter-*-generic-arm64-minimal.zip`を選択
4. 再起動

Happy Hacking.

### 今後の予定
- Nethunter GKI Kernel Builderを公開する

## クレジット

- [Kali NetHunter](https://www.kali.org/docs/nethunter/)
- [LineageOS](https://lineageos.org/) カーネルソース
- [Magisk](https://github.com/topjohnwu/Magisk) by topjohnwu
- bluejay 版の実装: [RishiRats/bluejay-kali_nethunter](https://github.com/RishiRats/bluejay-kali_nethunter)
- カーネルモジュールフラグ有効化と簡易ガイド: [fillwithjoy1/pixel-6-kernel](https://github.com/fillwithjoy1/pixel-6-kernel)
