# Simon Says: Buildroot patch

This patch adds my [Simon Says game](https://github.com/savra0923/CourseProjectSimonSays) to the
course's Buildroot (`rpi-buildroot-2026.08`), for the Raspberry Pi 5.

## How to use it
From the folder of a clean Buildroot:
```bash
patch -p1 < /path/to/simon_says.patch
make trn_raspberrypi5_defconfig
make
```
Then write `output/images/sdcard.img` to an SD card. The game starts when the Pi turns on.

The Pi needs a network connection to set its clock. For Wi-Fi, put your network's name and
password in `board/raspberrypi5/logtel-overlay/etc/wpa_supplicant.conf` before the last `make`.

## What it changes

| File | Change |
|---|---|
| `package/simon_says/` | The game's package. Buildroot downloads the game from GitHub, by its version tag |
| `package/Config.in` | Adds the package to the menu, under "Developer Packages" |
| `configs/trn_raspberrypi5_defconfig` | Turns on the game, rsyslog, NTP and the timezone, and makes the filesystem 200 MB |
| `board/raspberrypi/config_5.txt` | Turns on PWM on GPIO 12, for the buzzer |
| `board/raspberrypi/logtel-overlay/etc/rsyslog.conf` | Where the system's messages go |

The package also turns on what the game needs: libgpiod, c-periphery and monit.

## How it was made
`original` is the clean Buildroot, and `modified` is a copy of it with my changes. The options were
saved with `make savedefconfig`, which writes only the ones that differ from the defaults:
```bash
cd modified
make trn_raspberrypi5_defconfig
make menuconfig
make savedefconfig
cd ..
diff -ruN --no-dereference original modified > simon_says.patch
```
Remove `output`, `dl` and `.config*` from `modified` before running `diff`.
