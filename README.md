# Simon Says: Buildroot patch

This patch adds my Simon Says memory game to the course's Buildroot (`rpi-buildroot-2026.08`), for
the Raspberry Pi 5. After you build the image and write it to an SD card, the game starts when the
Pi turns on.

**The game's code, its wiring and how it works are in the project repository:**
https://github.com/savra0923/CourseProjectSimonSays

The patch does not contain the game's code. It adds a Buildroot package, and Buildroot downloads
the game from GitHub during the build.

## What you need
- A Raspberry Pi 5, with the LEDs, buttons and buzzer connected as in the
  [wiring section](https://github.com/savra0923/CourseProjectSimonSays#wiring)
- An SD card and a card reader
- A Linux computer with an internet connection
- A clean copy of `rpi-buildroot-2026.08`

## Install

### 1. Download the patch
```bash
git clone https://github.com/savra0923/CourseProjectSimonSays_patch.git
```

### 2. Apply it
Go to the folder of the clean Buildroot, and check that the patch fits. This changes nothing:
```bash
cd /path/to/rpi-buildroot-2026.08
patch -p1 --dry-run < /path/to/CourseProjectSimonSays_patch/simon_says.patch
```
If there is no `FAILED` in the output, apply it:
```bash
patch -p1 < /path/to/CourseProjectSimonSays_patch/simon_says.patch
```

### 3. Set up the Wi-Fi
The Pi has no battery for its clock, so it gets the time from the network. The patch adds my own
networks. To use yours, change them in `board/raspberrypi/logtel-overlay/etc/wpa_supplicant.conf`:
```
network={
	ssid="your network"
	psk="your password"
}
```
To keep the password itself out of the file, run `wpa_passphrase "your network"`, type the
password, and copy only the `psk=` line without the `#`.

Without a network the game still works, but the dates in its logs are wrong.

### 4. Build the image
```bash
make trn_raspberrypi5_defconfig
make
```
The first command loads all the settings, so there is no need for `menuconfig`. The first build
takes a long time.

### 5. Write it to the SD card
Find the name of the card with `lsblk`. **Check it carefully: `dd` erases the disk you give it.**
Replace `sdX` with that name:
```bash
lsblk
sudo dd if=output/images/sdcard.img of=/dev/sdX bs=4M status=progress conv=fsync
```

### 6. Check that it works
Put the card in the Pi and turn it on. After about a minute, press any button to start a game.

You can also connect with SSH. The user is `root` and the password is `root`, as in the course's
image:
```bash
ssh root@PI_ADDRESS
monit summary                   # both simon_says lines should be OK
ls /var/log/simon_says          # one log for each game
```

## What the patch changes

| File | Change |
|---|---|
| `package/simon_says/` | The game's package. It downloads the game by its version tag |
| `package/Config.in` | Adds the package to the menu, under "Developer Packages" |
| `configs/trn_raspberrypi5_defconfig` | Turns on the game, SSH (dropbear), rsyslog, NTP and the timezone (Asia/Jerusalem) |
| `board/raspberrypi/config_5.txt` | Turns on PWM on GPIO 12, for the buzzer |
| `board/raspberrypi/logtel-overlay/etc/rsyslog.conf` | Where the system's messages go |
| `board/raspberrypi/logtel-overlay/etc/wpa_supplicant.conf` | Adds Wi-Fi networks |
| `board/raspberrypi/permissions.txt` | Lets only root read `/etc/monitrc` and `/etc/wpa_supplicant.conf` (mode 600). `BR2_ROOTFS_DEVICE_TABLE` in the defconfig points to it |

The package also turns on what the game needs: libgpiod, c-periphery and monit.

## Remove the patch
From the Buildroot folder:
```bash
patch -R -p1 < /path/to/CourseProjectSimonSays_patch/simon_says.patch
```

## How the patch was made
`original` is the clean Buildroot, and `modified` is a copy of it with my changes. The settings were
saved with `make savedefconfig`, which writes only the ones that differ from the defaults:
```bash
cd modified
make trn_raspberrypi5_defconfig
make menuconfig
make savedefconfig
cd ..
diff -ruN --no-dereference original modified > simon_says.patch
```
- Remove `output`, `dl` and `.config*` from `modified` before running `diff`.
- `savedefconfig` removes `BR2_PACKAGE_LIBGPIOD=y`, because the game's package already turns it on.
  I put it back by hand, to keep the setting from the original file.
