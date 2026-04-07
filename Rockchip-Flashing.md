# Rockchip-Specific

## Install RKDevelopTool

### Linux (Debian-based)

Install prereqs
```sh
sudo apt-get update
sudo apt-get install -y build-essential git wget
sudo apt-get install -y libudev-dev libusb-1.0-0-dev dh-autoreconf pkg-config libusb-1.0
```

Download & Compile `rkdeveloptool`
```sh
git clone https://github.com/rockchip-linux/rkdeveloptool
cd rkdeveloptool
autoreconf -i
./configure
make -j $(nproc)
```

### MacOS
```sh
brew tap IgorKha/homebrew-rkdeveloptool
brew install rkdeveloptool
```

### Windows
```
🤪
```

## Connect Device

Connect & Boot your Board into Maskrom mode. Usually there is a button to hold for 5 seconds during boot else check your manufactures website.

List attached devices
```
rkdeveloptool ld
```

## Erase Flash

```sh
sudo rkdeveloptool ef
```

## Flash to eMMC

Todo