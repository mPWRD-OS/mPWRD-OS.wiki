## Install RKDevelopTool

### Linux (Debian/Ubuntu)
```sh
sudo apt-get install rkdeveloptool
```

### Linux (Fedora)
```sh
sudo dnf install rkdeveloptool
```

### MacOS
```sh
brew tap IgorKha/homebrew-rkdeveloptool
brew install rkdeveloptool
```

### Windows

Download:
[RockChip Drivers](https://github.com/mPWRD-OS/rockchip-tools/raw/refs/heads/main/bin/windows/DriverAssitant_v5.13-3cf0b96b204685e5742c99ab00d204f9.zip)
|
[RKDevTool](https://github.com/mPWRD-OS/rockchip-tools/raw/refs/heads/main/bin/windows/RKDevTool_Release_v3.31-a046c37740ea2e7801b634eeecbac9dd-English.zip)

## Connect Device

Connect & Boot your Board into Maskrom mode. Usually there is a button to hold for 5 seconds during boot else check your manufactures website.

List attached devices
```
rkdeveloptool ld
```

## Erase Flash
> [!TIP]
> Remove the MicroSD card before erasing.


Necessary on boards that come pre-flashed from the factory.

```sh
sudo rkdeveloptool ef
```

## Flash to eMMC
Only necessary / supported on *Luckfox Lyra Ultra*

Write image to flash
```sh
# Example, replace .img with the image you downloaded.
rkdeveloptool wl 0 mPWRD-OS_26.05.0-trunk_Luckfox-lyra-ultra-w_trixie_vendor_6.1.115_minimal.img
```

Optional: Reboot the device
```sh
rkdeveloptool rd
```
You can also simply remove power at this stage.