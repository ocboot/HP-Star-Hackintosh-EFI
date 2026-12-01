# HP Star — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-4-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HP Star** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HP Pavilion 14 Pavilion Laptop 14 ce0xxx** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Star-Hackintosh-EFI/releases/download/latest/HP-Pavilion-14-Pavilion-Laptop-14-ce0xxx-EFI.7z) · [Details](https://ocboot.com/hp-14-pavilion-laptop-14-ce0xxx-efi/) |
| **HP Pavilion 15 Laptop 15s du1xxx** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Star-Hackintosh-EFI/releases/download/latest/HP-Pavilion-15-Laptop-15s-du1xxx-EFI.7z) · [Details](https://ocboot.com/hp-15-laptop-15s-du1xxx-efi/) |
| **HP Pavilion 15 Laptop 15s dy0xxx** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Star-Hackintosh-EFI/releases/download/latest/HP-Pavilion-15-Laptop-15s-dy0xxx-EFI.7z) · [Details](https://ocboot.com/hp-15-laptop-15s-dy0xxx-efi/) |
| **HP Pavilion 15 Laptop 15s fq1xxx** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Star-Hackintosh-EFI/releases/download/latest/HP-Pavilion-15-Laptop-15s-fq1xxx-EFI.7z) · [Details](https://ocboot.com/hp-15-laptop-15s-fq1xxx-efi/) |

## Model Notes & BIOS Settings

### HP Pavilion 14 Pavilion Laptop 14 ce0xxx

HP Pavilion 14, also compatible with Pavilion-14-ce0501sa.

Supports i5-8250U, i7-8550U, and i3-8130U variants.

### HP Pavilion 15 Laptop 15s du1xxx

For entry-level consumer laptops including HP 15s-du, 15s-dr, and 14s-dq with 10th-gen Intel processors.

Installation Notes:
1. Audio Codec Difference: Uses Realtek ALC255, which differs from the ALC236 in the HP 348 G7—do not mix EFIs.
2. BIOS Storage Mode: 10th-gen HP consumer laptops commonly have RST mode locked; if drives are not detected, check whether BIOS allows switching to AHCI.

### HP Pavilion 15 Laptop 15s dy0xxx

For HP Laptop 15s and 14s models with 8th-gen Intel Whiskey Lake processors.

Wireless & Usage Tip: The tested unit was upgraded to a Killer AX1650 card (based on Intel AX200), and Wi-Fi 6 works properly.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HP-Star-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
