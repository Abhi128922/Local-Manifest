# ⚡ Axion Os — Installation Guide for OnePlus 12R (Aston)

# ⚡ Axion OS — Installation Guide
### OnePlus 12R (Aston)

Welcome to Axion OS for the OnePlus 12R.

> **Firmware:** Required firmware is included in all builds.
>
> **GAPPS / VANILLA:** Both variants follow the same installation procedure. Always use the `.img` files (or extract `img.zip`) from the same folder as your ROM ZIP. Switching variants requires a Clean Flash.
>
> **Root:** All builds are unrooted by default. Root instructions are provided below.

---

## ⚠️ Before You Begin

- Ensure your bootloader is unlocked.
- Back up your important data before flashing.
- Use files specifically provided for **OnePlus 12R (Aston)**.
- Keep your device sufficiently charged.
- Do not disconnect your device during flashing.
- Clean Flash and firmware flashing will erase user data.
- Never mix image files from different ROM builds or variants.

### Required Tools

| Tool | Download |
|---|---|
| ADB & Fastboot | [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools) |
| OrangeFox | [Official Download Portal](https://orangefox.download/) |
| KernelSU | [Installation Guide](https://kernelsu.org/guide/installation.html) |

Use an Aston-compatible OrangeFox build from your device maintainer. Do not assume every listed recovery supports Aston.

---

## 01. Clean Flash — Fastboot + ADB Sideload

Recommended for fresh installations.

No additional firmware flashing is required when using the included firmware and matching images.

**Step 1 — Enter Bootloader**

Reboot your device into Bootloader / Fastboot mode.

**Step 2 — Flash Required Images**

Extract `img.zip` or use the individual `.img` files from your selected GAPPS or VANILLA folder.

```bash
fastboot flash boot boot.img
fastboot flash dtbo dtbo.img
fastboot flash init_boot init_boot.img
fastboot flash vbmeta vbmeta.img
fastboot flash vbmeta_system vbmeta_system.img
fastboot flash vendor_boot vendor_boot.img
fastboot flash recovery recovery.img
```

**Step 3 — Boot into Recovery**

```bash
fastboot reboot recovery
```

**Step 4 — Sideload ROM**

Navigate to:

`Apply update → Apply from ADB`

Execute:

```bash
adb sideload <ROM-file>.zip
```

**Step 5 — Additional Packages**

If recovery prompts for additional packages:

- GAPPS: Select `No`.
- VANILLA: Select `No` for a pure Vanilla installation.
- Select `Yes` only when installing an additional ZIP with VANILLA.

**Step 6 — Format Data**

Navigate to:

`Factory reset → Format data / factory reset`

Confirm the operation.

**Step 7 — Reboot**

Select `Reboot system`.

---

## 02. Dirty Flash — Same Variant Updates

Supported update paths:

- GAPPS → GAPPS
- VANILLA → VANILLA

Switching variants requires a Clean Flash.

### Option A — Local Update

1. Download the latest ROM ZIP.
2. Navigate to **Settings → System → System updates**.
3. Tap `⋮ → Local update`.
4. Select the ROM ZIP.
5. Wait for installation to finish.
6. Tap **Reboot**.

**Do not format data.**

### Option B — Recovery / ADB Sideload

1. Reboot into recovery.
2. Sideload the updated ROM:

```bash
adb sideload <ROM-file>.zip
```

Alternatively, flash the ZIP through a compatible OrangeFox recovery.

3. Reboot into the system.

**Do not format data.**

### Dirty Flash Troubleshooting

If issues occur after updating:

1. Retry Local Update or flash the ROM ZIP.
2. Reboot into recovery.
3. Select `Format data / factory reset`.
4. Reboot into the system.

If the device still fails to boot, perform a complete Clean Flash using Method 01.

> **Root users:** Dirty flashing restores the clean, unrooted boot image. Follow the Optional Root instructions to restore root.

---

## 03. OrangeFox Recovery

> Use an Aston-compatible OrangeFox build only. Do not use this method to flash stock firmware.

**Step 1 — Flash OrangeFox**

Boot into Bootloader mode and execute the following only if the supplied Aston recovery is designed for a dedicated recovery partition:

```bash
fastboot flash recovery <orangefox-recovery>.img
fastboot reboot recovery
```

Follow the device maintainer's instructions if the recovery uses a different installation method.

**Step 2 — Flash ROM**

1. Open **Files** in OrangeFox.
2. Locate and select the ROM ZIP.
3. Swipe to confirm flashing.

**Step 3 — Reboot to Recovery**

Once flashing is complete, reboot back into recovery.

**Step 4 — Format Data**

Navigate to:

`Wipe → Format Data`

Enter `yes` and confirm.

Skip this step when performing a Dirty Flash.

**Step 5 — Reboot**

Select `Reboot → System`.

---

## 04. Fastboot Firmware Flasher

> Requires Fastboot Firmware Flasher v2.0.0.6 or newer. Use only compatible stock firmware or custom ROM packages specifically prepared for Aston. This method erases user data.

**Step 1 — Download Files**

Download Fastboot Firmware Flasher and the required stock firmware or compatible custom ROM package.

**Step 2 — Extract Firmware**

1. Open Fastboot Firmware Flasher.
2. Unpack the downloaded firmware ZIP.
3. Extract `payload.bin` into individual image files.

**Step 3 — Connect Device**

Boot your device into Bootloader mode and connect it to your PC.

**Step 4 — Start Flashing**

1. Select the extracted firmware folder.
2. Verify the selected images and target device.
3. Start the flashing process.

**Step 5 — Wait**

Allow the process to complete. Do not disconnect your device.

**Step 6 — Reboot**

Once flashing is complete, reboot into the system.

---

## 05. Fix Sideload Errors

If ADB sideload fails, follow these steps.

**Step 1 — Enter Recovery**

Reboot your device into recovery mode.

**Step 2 — Enter Fastbootd / Bootloader**

Use the recovery menu or execute:

```bash
# Enter Fastbootd
adb reboot fastboot

# OR enter Bootloader
adb reboot bootloader
```

**Step 3 — Wipe Super Partition (Advanced)**

Only perform this operation if the device maintainer specifically instructs you to do so and supplies the matching `super_empty.img`.

```bash
fastboot wipe-super super_empty.img
```

Do not use an arbitrary `super_empty.img` or perform this step as a routine sideload fix.

**Step 4 — Return to Recovery**

```bash
fastboot reboot recovery
```

**Step 5 — Format Data**

Select `Format data / factory reset`.

**Step 6 — Sideload ROM**

```bash
adb sideload <ROM-file>.zip
```

**Step 7 — Reboot**

Reboot into the system and complete the initial setup.

---

## 06. Optional Root — KernelSU-Next + SUSFS

All Axion OS builds are unrooted by default.

Root is optional and should only be installed using the matching image provided for the current Aston build.

**Step 1 — Locate Root Image**

Obtain `boot-ksunSUSFS.img` from the matching build package, if provided.

**Step 2 — Enter Bootloader**

Reboot your device into Bootloader / Fastboot mode.

**Step 3 — Flash Root Image**

```bash
fastboot flash boot boot-ksunSUSFS.img
```

**Step 4 — Reboot**

```bash
fastboot reboot
```

**Step 5 — Verify Root**

After booting, open the compatible KernelSU-Next Manager and verify root access.

> **Important:** Never flash a root image from another device, ROM build, or incompatible kernel. If the matching root image is not provided, do not substitute a random boot image.

---

## Credits

- Axion OS Team
- LineageOS Team
- OnePlus 12R Device Maintainers
- KernelSU-Next & SUSFS Developers

---

**Axion OS — Built for Aston.**
