# Flashing Guide — Motorola moto g15 / g15 power / g05 (`lamu`)

This guide applies to **all custom ROM builds** for the unified `lamu` platform (`moto g15`, `moto g15 power`, and `moto g05`).

> [!WARNING]
> Unlocking the bootloader and wiping data will **erase all user data** on your device. Back up everything important before proceeding.

---

## Prerequisites

1. **Unlocked Bootloader** on your Motorola `lamu` / `lamul` device.
2. **Stock Android 15 firmware** installed prior to switching to custom ROMs (ensures matching vendor firmware/modem).
3. A PC with the latest **Android SDK Platform Tools** (`adb` and `fastboot`) and proper USB drivers.
4. Both files from the release post:
   - The **ROM `.zip`** package
   - The **`lamu-fastboot-images.zip`** package (contains `boot.img`, `vendor_boot.img`, `dtbo.img`, `init_boot.img`)

---

## Clean Install (First Time / Switching ROMs)

1. **Extract `lamu-fastboot-images.zip`** into a folder on your PC.
2. **Reboot the phone into Bootloader (Fastboot) mode:**
   - Power off the device, then hold **Volume Down + Power**, or run:
     ```bash
     adb reboot bootloader
     ```
3. **Flash the 4 fastboot images** from the extracted folder:
   ```bash
   fastboot flash boot boot.img
   fastboot flash vendor_boot vendor_boot.img
   fastboot flash dtbo dtbo.img
   fastboot flash init_boot init_boot.img
   ```
4. **Boot into Recovery:**
   ```bash
   fastboot reboot recovery
   ```
5. **Format Data:**
   - Using volume/power keys (or touch if supported), select **Factory reset** → **Format data/factory reset** → confirm.
   - Return to the main recovery menu.
6. **Sideload the ROM:**
   - Select **Apply update** → **Apply from ADB**.
   - On your PC, run:
     ```bash
     adb sideload <rom-filename>.zip
     ```
   - *(Note: sideload may pause around 47% and finish normally — wait until it completes.)*
7. **Optional Add-ons (GApps / MicroG / Root on Vanilla builds):**
   - If you are flashing an add-on ZIP after the ROM, **reboot to recovery** first when prompted (or select **Advanced → Reboot to recovery**), then sideload the add-on ZIP.
8. **Reboot:**
   - Select **Reboot system now**. First boot may take a few minutes.

---

## Updating (Dirty Flash — Same ROM)

1. Reboot into **Recovery** (from power menu or `adb reboot recovery`).
2. Select **Apply update** → **Apply from ADB**.
3. Run:
   ```bash
   adb sideload <new-rom-filename>.zip
   ```
4. Select **Reboot system now** (do **not** format data).

---

## Notes

- **Play Integrity & Kaeru Bootloader:** Builds include the Kaeru-patched bootloader for hardware-backed attestation. If you use root/Zygisk + PIF, keep `spoofProvider=false` so the hardware TEE chain is preserved.
- **Support:** Need help? Join the community group linked in the release post.
