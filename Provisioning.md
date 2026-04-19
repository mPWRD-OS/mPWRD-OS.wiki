**mPWRD-OS** supports easy first-time provisioning via Bluetooth or a temporary WiFi AP.

Especially useful on devices without an Ethernet port.

## BLE Provisioning
Powered by 🏠 [Nymea-NetworkManager](https://github.com/nymea/nymea-networkmanager)

Supported Boards:
- Raspberry Pi (64-bit)

### Walkthrough
1. Flash SD Card, Power on the board.
2. Use the 📸 [Meshtastic Flasher](https://flasher.meshtastic.org/) `mPWRD-OS WiFi Provisioning` feature
   (works on Windows/MacOS/Mobile Chrome)
<img width="332" height="75" alt="image" src="https://github.com/user-attachments/assets/6171e996-5822-4256-89b4-d10a992fbe78" />

3. Select WiFi network, connect!
4. Connect to your board via SSH.

## Web Provisioning
Powered by 🌐 [armbian-web-config](https://github.com/Grippy98/armbian-web-config)

Supported Boards:
- Luckfox Lyra Zero W
- Luckfox Lyra Ultra W

### Walkthrough
1. Flash SD Card, Power on the board.
2. Use a WiFi-enable device to connect to the `armbiansetup` network.

   | 🛜 SSID      | 🔑 Password   |
   | ------------ | ------------- |
   | armbiansetup | `armbian1234` |

3. Navigate to https://10.42.0.1:8080 -- follow the instructions on-screen.
![armbian-web-config](https://raw.githubusercontent.com/Grippy98/armbian-web-config/master/screenshots/step1.png)
4. Connect to your board via SSH.