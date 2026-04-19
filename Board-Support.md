| Chipset  | Board                    | Status    | `meshtasticd` status |
| -------- | ------------------------ | --------- | -------------------- |
| BCM2711  | 🍓 Raspberry Pi (64-bit) | Supported | ✅ `beta`            |
| RK3506G  | 🛜 EByte ECB41-PGE       | Supported | 🧪 `alpha`           |
| RK3506G  | 🦊 Luckfox Lyra Plus     | Supported | 🧪 `alpha`           |
| RK3506B  | 🦊 Luckfox Lyra Ultra W  | Supported | 🧪 `alpha`           |
| RK3506B  | 🦊 Luckfox Lyra Zero W   | Supported | 🧪 `alpha`           |
| RK3506J  | 🐈 ForLinx OK3506-S12    | Supported | 🧪 `alpha`           |
| RV1106G  | 🦊 Luckfox Pico Max      | Supported | 🚧 `daily`           |
| RV1103G  | 🦊🤏 Luckfox Pico Mini   | Supported | ✅ `beta`            |
| RV1103B  | 🧅 OnionIOT Omega4       | Todo      |                      |
| UEFI     | 🖥️ Generic x86_64 UEFI   | Dev       | ✅ `beta`            |

# Raspberry Pi (64-bit)
| Status       | Setup methods                             |
| ------------ | ----------------------------------------- |
| ✅ Supported | Ethernet (SSH), BLE via [Meshtastic Flasher](https://flasher.meshtastic.org/) |

Although the images are labeled "Rpi4b", they are compatible with all 64-bit Raspberry Pi models.

Supported Raspberry Pi models:
- 3, Zero 2, CM3
- 4, Pi400, CM4
- 5, Pi500, CM5

Not Supported: Pi 1, Pi Zero 1, Pi 2

Plug and Play: HAT+ autoconf

# EByte ECB41-PGE
> [!WARNING]
> This board has onboard NAND-flash that must be erased before mPWRD-OS can be used.
>
> Follow the "Erase Flash" instructions in [Rockchip Flashing](../Rockchip-Flashing).

| Status       | Setup method   |
| ------------ | -------------- |
| ✅ Supported | Ethernet (SSH) |

Standard 'Pi Hat' interface

# Luckfox Lyra Plus
Also supports Luckfox Lyra (non-Plus)
> [!WARNING]
> Luckfox Lyra **Plus** and Luckfox Lyra **B** have onboard NAND-flash that must be erased before mPWRD-OS can be used.
>
> Follow the "Erase Flash" instructions in [Rockchip Flashing](../Rockchip-Flashing).

| Status       | Setup method   |
| ------------ | -------------- |
| ✅ Supported | Ethernet (SSH) |


Plug and Play: [Waveshare Pi Pico SX1262 LoRa Hat](http://waveshare.com/wiki/Pico-LoRa-SX1262)

# Luckfox Lyra Ultra W
> [!WARNING]
> This board has onboard eMMC and must be flashed directly.
>
> Follow the "Flash to eMMC" instructions in [Rockchip Flashing](../Rockchip-Flashing).

| Status       | Setup methods                             |
| ------------ | ----------------------------------------- |
| ✅ Supported | Ethernet (SSH), WiFi (armbian-web-config) |

Plug and Play: [wehooper4 'Luckfox Ultra' Hat](https://github.com/wehooper4/Meshtastic-Hardware/tree/main/Luckfox%20Ultra%20Hat)

# Luckfox Lyra Zero W
> [!WARNING]
> This board has onboard NAND-flash that must be erased before mPWRD-OS can be used.
>
> Follow the "Erase Flash" instructions in [Rockchip Flashing](../Rockchip-Flashing).

| Status       | Setup methods             |
| ------------ | ------------------------- |
| ✅ Supported | WiFi (armbian-web-config) |

Standard 'Pi Hat' interface

# ForLinx OK3506-S12
> [!WARNING]
> This board has onboard NAND-flash that must be erased before mPWRD-OS can be used.
>
> Follow the "Erase Flash" instructions in [Rockchip Flashing](../Rockchip-Flashing).

| Status       | Setup method   |
| ------------ | -------------- |
| ✅ Supported | Ethernet (SSH) |

Standard 'Pi Hat' interface

# Luckfox Pico Max
> [!WARNING]
> This board has onboard NAND-flash that must be erased before mPWRD-OS can be used.
>
> Follow the "Erase Flash" instructions in [Rockchip Flashing](../Rockchip-Flashing).

| Status       | Setup method   |
| ------------ | -------------- |
| ✅ Supported | Ethernet (SSH) |

Plug and Play: [Waveshare Pi Pico SX1262 LoRa Hat](http://waveshare.com/wiki/Pico-LoRa-SX1262)

# Luckfox Pico Mini
> [!WARNING]
> Luckfox Pico Mini **A** has onboard NAND-flash that must be erased before mPWRD-OS can be used.
>
> Follow the "Erase Flash" instructions in [Rockchip Flashing](../Rockchip-Flashing).

| Status       | Setup method   |
| ------------ | -------------- |
| ✅ Supported | Ethernet (SSH) |

Plug and Play: [femtofox](https://github.com/femtofox/femtofox)

# OnionIOT Omega4
| Status       | Setup method   |
| ------------ | -------------- |
| 🚧 Todo      | Ethernet (SSH) |

# Generic x86_64 UEFI
| Status       | Setup methods        |
| ------------ | -------------------- |
| 🤓 Dev       | SSH, VM Console, etc |

Only used for Development/Testing.

