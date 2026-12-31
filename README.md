# Samsung Galaxy J1 (SM-J100H) – Custom ROM Repository

## Device
- **Model:** Samsung Galaxy J1 (SM-J100H)
- **Codename:** j13g
- **ROM:** LineageOS 14.1 (Android 7.1.2 Nougat) – Unofficial
- **Status:** Discontinued / Community Port

## Download
- **ROM ZIP:** [Download here](https://easyupload.io/d/V7jHO#lX5mcOyl9p)
- **TWRP Recovery (Odin flashable):** Included in this repository (`SM-J100H-TWRP-3.0.3-Material-UNOFFICIAL.zip`)
- **Odin:** Included in this repository (`Odin3 v3.14.1_3B_PatcheD.zip`)

## ⚠️ Important Notes
- **This ROM is NOT signed with official keys.** If you get **Error 21 / Signature verification failed** in recovery, you must sign the ZIP yourself with `signapk.jar` + testkeys.
- **GApps cannot be flashed** due to the small system partition. Do NOT flash GApps.
- **First boot may take a long time** (deodexed build). Do not assume a bootloop immediately.
- **TWRP 3.0.3 is old.** For LineageOS 16.0 / 17.1, TWRP 3.7.0-9.0 is recommended. For LineageOS 14.1, TWRP 3.0.3 may work, but if flashing fails, try a newer TWRP.

## Prerequisites
- **Samsung USB Drivers** installed on your PC
- **Odin3** (included in this repo)
- **TWRP Recovery** for SM-J100H (included in this repo)
- **USB cable** that supports data transfer
- **Backup** your data – flashing wipes the phone

## Installation Steps (Odin + TWRP)
1. **Enable Developer Options:** Settings → About Phone → tap "Build Number" 7 times.
2. **Enable USB Debugging** and **OEM Unlocking** (if available) in Developer Options.
3. **Boot into Download Mode:** Turn off phone → hold **Volume Down + Home + Power** → press **Volume Up** to continue.
4. **Connect phone to PC** via USB. Odin should detect it (blue/yellow box in ID:COM).
5. **Load TWRP into Odin:** Click **AP** → select the TWRP `.tar` file.
6. **Uncheck Auto Reboot** in Odin.
7. **Click Start** → wait for **PASS!**
8. **Boot into TWRP immediately:** Hold **Volume Up + Home + Power** until TWRP appears.
9. **Wipe:** In TWRP → Wipe → Advanced Wipe → select **System, Data, Cache, Dalvik** → Swipe to Wipe.
10. **Flash ROM:** Install → select the ROM ZIP → Swipe to confirm.
11. **Reboot System.**

## Known Issues (LineageOS 14.1 for SM-J100H)
- Offline charging does not work
- STK hangs after choosing a subscription
- Front camera displays 0.3MP instead of 2MP

## Sources
- XDA Thread: `[ROM][7.1.2] Lineage Os 14 SM-J100H [DISCONTINUE]`
- TWRP 3.7.0-9.0 Thread: `[RECOVERY] TWRP 3.7.0-9.0 for the Samsung Galaxy J1`
