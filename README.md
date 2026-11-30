# ROG Zephyrus M16 GU603ZM — Hackintosh OpenCore EFI

Hackintosh OpenCore EFI Archive  
ASUS ROG Zephyrus M16 GU603ZM on macOS 26 Tahoe (26.7.3 / 25G342)

---

## 1. Machine Overview

| Item         | Details                                                                                  |
| ------------ | ---------------------------------------------------------------------------------------- |
| Platform     | Intel 12th gen (Alder Lake) — Intel iGPU + NVIDIA dGPU (hybrid, dGPU undriven)           |
| Audio        | Realtek ALC285 (10EC:0285), enumerated via Intel SST bus, ACPI name `HDAS`               |
| Wi-Fi        | Intel AX211 — ForbiddenItlwm 0.5.4 + BTLEAdvFixup (AirDrop / AWDL)                       |
| Bluetooth    | Intel AX211 — IntelBluetoothFirmware 2.5.3 + BlueToolFixup 2.7.3 (FixA2DP)               |
| Input        | VoodooI2C + VoodooI2CHID (trackpad), VoodooPS2Controller (keyboard, incl. function keys) |
| USB          | USBToolBox + UTBMap                                                                      |
| Ethernet     | RTL8125 via RTL812xLucy                                                                  |
| SMBIOS       | MacBookPro16,4                                                                           |
| Power / S0ix | S0ixStandby / HibernationFixup / SSDT-DEEPIDLE / S0ix-related boot-args                  |
| Bootloader   | OpenCore 1.x (OpenCanopy GUI, ResetNvramEntry)                                           |

---

## 2. Directory Structure

```
EFI/
├── BOOT/
│   └── BOOTx64.efi              # Boot entry
└── OC/
    ├── OpenCore.efi
    ├── config.plist             # Active configuration
    ├── ACPI/                    # SSDT / patched DSDT
    ├── Drivers/                 # UEFI drivers
    ├── Kexts/                   # Kernel extensions
    ├── Resources/               # OpenCanopy icon resources
    ├── codec_dump.{txt,json}    # ALC285 codec node dump (captured from Windows)
    ├── probe-alc285.sh          # Live audio topology probe script
    └── config*.plist            # Staged config backups (see section 4)
```

### ACPI (12 tables, all enabled)

`DSDT.aml`, `SSDT-ALS0.aml`, `SSDT-SBUS.aml`, `SSDT-EC.aml`, `SSDT-MCHC.aml`,  
`SSDT-PLUG-ALT.aml`, `SSDT-PNLF.aml`, `SSDT-RTCAWAC.aml`, `SSDT-USB-Reset.aml`,  
`SSDT-USBX.aml`, `SSDT-XOSI.aml`, `SSDT-DEEPIDLE.aml`

### Drivers (5, all enabled)

`apfs_aligned.efi`, `HfsPlus.efi`, `OpenCanopy.efi`, `OpenRuntime.efi`, `ResetNvramEntry.efi`

### Kexts (32 enabled)

| Kext                                                         | Purpose                                                  |
| ------------------------------------------------------------ | -------------------------------------------------------- |
| Lilu                                                         | Core patching framework                                  |
| VirtualSMC                                                   | SMC emulation                                            |
| WhateverGreen                                                | iGPU framebuffer / display patches                       |
| AppleALC + SimpleHDA                                         | Audio (layout-id 33); SimpleHDA restores output on Tahoe |
| AsusSMC                                                      | ASUS-specific sensors / hotkeys                          |
| BrightnessKeys                                               | Brightness hotkeys                                       |
| IntelBluetoothFirmware                                       | Intel Bluetooth firmware injection                       |
| BlueToolFixup                                                | Bluetooth stack patches (FixA2DP build)                  |
| BTLEAdvFixup                                                 | BLE advertising fix — required for AirDrop / AWDL        |
| ForbiddenItlwm                                               | Intel Wi-Fi (AX211) with AirDrop support                 |
| RTL812xLucy                                                  | Realtek 2.5GbE Ethernet                                  |
| VoodooPS2Controller (+ Keyboard plugin)                      | PS/2 keyboard                                            |
| VoodooI2C (+ Services / GPIO / Input plugins) + VoodooI2CHID | Trackpad                                                 |
| USBToolBox + UTBMap                                          | USB port mapping                                         |
| XHCI-unsupported                                             | XHCI controller quirk                                    |
| SMCBatteryManager + ECEnabler                                | Battery / EC reading                                     |
| SMCProcessor / SMCSuperIO / SMCLightSensor                   | SMC sensor plugins                                       |
| CpuTscSync                                                   | TSC sync across cores                                    |
| NVMeFix                                                      | NVMe power management                                    |
| S0ixStandby + HibernationFixup                               | Modern standby / sleep                                   |
| AMFIPass                                                     | AMFI bypass support                                      |
| RestrictEvents                                               | CPU name / board-id spoofing (`revpatch`)                |
| MHelper                                                      | Helper for the NullMoth dGPU approach                    |

### Kexts currently disabled

| Kext                                    | Reason                                                                |
| --------------------------------------- | --------------------------------------------------------------------- |
| IntelBTPatcher                          | Hooks the same function as BTLEAdvFixup — loading both causes a panic |
| CpuTopologyRebuild                      | Not needed with the current `ctrsmt=full` setup                       |
| UTBDefault                              | Superseded by UTBMap                                                  |
| VoodooPS2Mouse / Trackpad / VoodooInput | Trackpad handled by VoodooI2C                                         |
| AirportItlwm                            | Wi-Fi handled by ForbiddenItlwm                                       |

---

## 3. Key Configuration Notes

**Audio** — currently `alcid=33`. Six layout-ids have been tested historically: 31 / 33 / 71 / 52 / 61 / 66. Only 33 and 66 produce sound; 31 is unconfirmed (needs re-test); 71 / 52 / 61 are silent. The best layout for the headphone jack / external output is still undecided.

**Bluetooth** — headphones used to drop the connection 1–2 seconds after pairing. Root cause was the stock BlueToolFixup lacking the A2DP workaround: the Intel controller times out reading the Bluetooth hardware clock when the A2DP channel is set up. Fixed by swapping in the FixA2DP build (drop-in, same `CFBundleIdentifier`) and adding `-btlfxa2dpcheck`. Stable since.

**Wi-Fi / AirDrop** — handled by ForbiddenItlwm plus BTLEAdvFixup with a long chain of `-itlawdl*` arguments. `IntelBTPatcher` must remain disabled for this combination to work.

**Boot-args** (current):

```
-v debug=0x100 keepsyms=1 -vi2c-force-polling ctrsmt=full
-ibtcompatbeta -btlfxallowanyaddr -btlfxa2dpcheck
revpatch=sbvmm,cpuname nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth
amfi_get_out_of_my_way=0x1 amfi=0x80 ipc_control_port_options=0
nvrmacpibl=1 gfxrst=4 shda-lang=en alcdelay=1000 alcid=33 -shdahaloff -s0ixdbg -btleadv
-itlawdlcoexprobe -itlawdliface -itlawdlnativeup -itlawdlcoexrx -itlawdlcoextx
-itlawdlcoexmulti -itlawdlcoexdata -itlawdlmitx -itlawdlelicit -itlawdlcaps
-itlawdlsvcmerge -itlawdlawsync -itlawdlcoexbatx -itlawdlcoexpeerpause
```

**Machine identifier / serial / NIC address** — `config.plist` has been desensitized to placeholders (`SystemSerialNumber` = `XXXXXXXXXXXX`, `MLB` = `XXXXXXXXXXXXXXXXX`, `SystemUUID` = all zeros, `ROM` = six zero bytes). The desensitized version cannot boot or activate Apple services; it exists for safe archiving and sharing only. 

---



## 4. Current Status & Known Open Items

| Status | Item                       | Notes                                                                                                                           |
| ------ | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| ✅      | System                     | Boots and runs stably                                                                                                           |
| ✅      | Wi-Fi / AirDrop            | ForbiddenItlwm + BTLEAdvFixup                                                                                                   |
| ✅      | Bluetooth audio            | Headphone drop-outs resolved via FixA2DP                                                                                        |
| ✅      | Audio output               | ALC285, `alcid=33`                                                                                                              |
| ✅      | Battery / brightness / USB | SMC + VoodooI2C + UTBMap                                                                                                        |
| ⚠️     | Function keys              | Some mappings incomplete at the PS2 keyboard layer; rarely used, deferred                                                       |
| ⚠️     | Headphone jack             | Best layout (33 ↔ 66) not yet finalized                                                                                         |
| ⚠️     | Trackpad                   | I2C bus timeout under Tahoe (`Timeout waiting for bus to accept transfer request`); basic functionality only, forks didn't help |
| ⚠️     | NVIDIA dGPU                | No macOS driver — kept from panicking via NullMoth, no acceleration                                                             |

---

## 5. TODO

- [ ] Complete function-key mapping (PS2 keyboard layer)
- [ ] Finalize headphone jack / external audio layout (33 vs 66)
- [ ] Revisit the trackpad I2C timeout if a working fork appears
- [ ] Clean up historical config snapshots that no longer have reference value
