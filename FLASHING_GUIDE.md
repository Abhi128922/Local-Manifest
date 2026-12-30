# ⚡ Axion Os — Installation Guide for OnePlus 12R (Aston)

> Welcome to Axion Os for OnePlus 12R.

# ⚡ ROM Flashing Guide — Aston

> **Firmware:** Included in all builds.
>
> **GAPPS / VANILLA:** Flashing procedures are identical. Always use the `.img` files (or extract `img.zip`) from the same folder as your ROM ZIP. Switching variants requires a **Clean Flash**.
>
> **Root:** All builds are unrooted by default. Refer to Optional Root if required.

---

## 01. Clean Flash — Fastboot + ADB Sideload

\<badge color="success">Recommended for fresh installations\</badge>

No slot or firmware requirements. Can be flashed over any ROM.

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

In recovery, navigate to:

`Apply update → Apply from ADB`

```bash
adb sideload <ROM-file>.zip
```

**Step 5 — Additional Packages**

If recovery prompts for additional packages:

- **GAPPS:** Select `No`.
- **VANILLA:** Select `No` for a pure Vanilla installation.
- Select `Yes` only when installing an additional ZIP with VANILLA.

**Step 6 — Format Data**

Navigate to `Factory reset → Format data / factory reset`.

**Step 7 — Reboot**

Select `Reboot system`.

---

## 02. Dirty Flash — Same Variant Updates

> **Important:** Only supported for:
>
> - GAPPS → GAPPS
> - VANILLA → VANILLA
>
> Switching variants requires a Clean Flash.

### Option A — Local Update

\<badge color="success">No PC required\</badge>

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

Alternatively, flash the ZIP through   OrangeFox.

3. Reboot into the system.

**Do not format data.**

### Dirty Flash Troubleshooting

If issues occur after updating:

1. Run Local Update again or flash the ROM ZIP.
2. Reboot into recovery.
3. Select **Format data / factory reset**.
4. Reboot into the system.

If the device still fails to boot, perform a complete Clean Flash using Method 01.

---

## 03. OrangeFox Recovery

> **Note:** Use OrangeFox only for custom ROMs. Do not use this method to flash stock firmware.

**Step 1 — Flash OrangeFox**

Boot into Bootloader mode and execute:

```bash
fastboot flash recovery <orangefox-recovery>.img
fastboot reboot recovery
```

**Step 2 — Flash ROM**

1. Open **Files** in OrangeFox.
2. Locate and select the ROM ZIP.
3. Swipe to confirm flashing.

**Step 3 — Reboot to Recovery**

Once flashing is complete, reboot back into recovery.

**Step 4 — Format Data**

Navigate to **Wipe → Format Data**, enter `yes`, and confirm.

*Skip this step when performing a Dirty Flash.*

**Step 5 — Reboot**

Select **Reboot → System**.

---

## 04. Fastboot Firmware Flasher

> **Note:** Requires Fastboot Firmware Flasher v2.0.0.6 or newer. Supports stock firmware and compatible custom ROM packages specifically made for Aston. This method erases all user data.

**Step 1 — Download Files**

Download Fastboot Firmware Flasher and the required stock firmware or compatible custom ROM ZIP.

**Step 2 — Extract Firmware**

1. Open Fastboot Firmware Flasher.
2. Unpack the downloaded ZIP.
3. Extract `payload.bin` into individual image files.

**Step 3 — Connect Device**

Boot your device into Bootloader mode and connect it to your PC.

**Step 4 — Start Flashing**

Select the extracted firmware folder and start the flashing process.

**Step 5 — Wait**

Allow flashing to complete. Do not disconnect your device.

**Step 6 — Reboot**

Once finished, reboot into the system.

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

**Step 3 — Wipe Super Partition**

From the appropriate fastboot environment:

```bash
fastboot wipe-super super_empty.img
```

**Step 4 — Return to Recovery**

```bash
fastboot reboot recovery
```

**Step 5 — Format Data**

Select **Format data / factory reset**.

**Step 6 — Sideload ROM**

```bash
adb sideload <ROM-file>.zip
```

**Step 7 — Reboot**

Reboot into the system and complete the initial setup.

---

**Enjoy your Aston experience.**

## 4. Credits

- Axion Os Team
- LineageOS Team
- OnePlus 12R Device Maintainers
