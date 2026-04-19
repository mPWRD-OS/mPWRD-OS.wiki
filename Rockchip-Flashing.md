# Rockchip-Specific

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
[RockChip Drivers](https://wiki.luckfox.com/assets/files/DriverAssitant_v5.13-3cf0b96b204685e5742c99ab00d204f9.zip)
|
[RKDevTool](https://wiki.luckfox.com/assets/files/RKDevTool_Release_v3.31-a046c37740ea2e7801b634eeecbac9dd.zip)

## Connect Device

Connect & Boot your Board into Maskrom mode. Usually there is a button to hold for 5 seconds during boot else check your manufactures website.

List attached devices
```
rkdeveloptool ld
```

## Erase Flash
Necessary on boards that come pre-flashed from the factory.

```sh
sudo rkdeveloptool ef
```

## Flash to eMMC
Only necessary / supported on *Luckfox Lyra Ultra*

Coming soon™️