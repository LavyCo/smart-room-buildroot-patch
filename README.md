# Smart Room – Buildroot Integration v1.0.0

## Overview

This repository contains the Buildroot integration patch
for the Smart Room Embedded Linux project targeting
Raspberry Pi 5.

The application implements automatic and manual lighting
and fan control, temperature monitoring, motion detection
and process supervision.

## Related Repository

Application source code:

https://github.com/LavyCo/smart-room

## Repository Contents

| File | Description |
|---|---|
| smart-room.patch | Buildroot integration changes |
| README.md | Installation and validation instructions |

## Base Buildroot Distribution

The patch was created against the original Buildroot
distribution supplied during the Embedded Linux course.

- Platform: Raspberry Pi 5
- Architecture: ARM64
- Buildroot version: 2026.08
- Base archive: rpi-buildroot-2026.08.tar.gz
- Base configuration: trn_raspberrypi5_defconfig

### Original Archive SHA256

```text
ac5813e8a37d790b133d99f26436c975494b2689a2a8b97deb5a8b9d719325a1
```

### Patch SHA256

```text
875816d8ad6111858141dfd007118a4fd8a31bd1321e7f37308c8bffb19038eb
```

Use the original course distribution to reproduce
the validated build environment.

## Why BR2_EXTERNAL?

BR2_EXTERNAL allows project-specific packages and build
instructions to be maintained separately from Buildroot's
built-in package infrastructure.

This approach provides:

- Separation between application and platform integration.
- Integration with Buildroot dependency management.
- Package selection through menuconfig.
- Simplified maintenance.
- Reduced modifications to the original Buildroot tree.

The Smart Room package uses the generic-package
infrastructure and the Buildroot cross-compilation
toolchain.

Board-specific configuration changes are included in
the patch to support Raspberry Pi 5 hardware.

## Integration Changes

### Hardware Support

- I2C interface activation.
- I2C kernel module loading.
- RP1 hardware PWM configuration.
- Custom Device Tree Overlay.
- Automatic Device Tree Overlay compilation.
- Boot partition integration.

### Application Integration

- Automatic cross-compilation.
- Application installation.
- Configuration file installation.
- Runtime monitoring.
- Manual and automatic control.
- Serial terminal user interface.
- Automatic startup and process supervision.

### Dependencies

| Package | Purpose |
|---|---|
| libgpiod | GPIO control and event detection |
| c-periphery | Hardware PWM control |
| i2c-tools | I2C communication support |
| Monit | Process supervision and recovery |
| Dialog | Terminal user interface |
| ncurses | Terminal display support |

## Build Instructions

### 1. Prepare the Workspace

Use a Linux environment with the Buildroot prerequisites
installed.

```bash
mkdir -p ~/smart-room-workspace
cd ~/smart-room-workspace
```

### 2. Clone Both Repositories

```bash
git clone https://github.com/LavyCo/smart-room.git

git clone https://github.com/LavyCo/smart-room-buildroot-patch.git
```

Select the [v1.0.0 application release](https://github.com/LavyCo/smart-room/tree/v1.0.0) and the [matching integration patch](https://github.com/LavyCo/smart-room-buildroot-patch/tree/v1.0.0):

```bash
git -C smart-room checkout --detach v1.0.0
git -C smart-room-buildroot-patch checkout --detach v1.0.0
```

### Why the package version is 0.8.0

The validated patch retains `SMART_ROOM_VERSION = 0.8.0` in
`smart-room.mk`. This is the Buildroot package version.
With `SMART_ROOM_SITE_METHOD = local`, Buildroot reads the
application from the sibling `smart-room/` directory. The Git
checkout above selects the source code for the build.
Leave the patch unchanged to preserve its published SHA-256.

### 3. Extract the Original Course Archive

Adjust the archive path if necessary.

```bash
tar -xzf ~/Downloads/rpi-buildroot-2026.08.tar.gz
```

The workspace must contain the following directories
at the same level:

```text
smart-room-workspace/
├── smart-room/
├── smart-room-buildroot-patch/
└── rpi-buildroot-2026.08/
```

The Buildroot package uses a relative path to locate
the application source repository.

### 4. Apply the Patch

```bash
cd ~/smart-room-workspace/rpi-buildroot-2026.08
```

Verify compatibility:

```bash
git apply --check ../smart-room-buildroot-patch/smart-room.patch
```

Apply the patch after successful verification:

```bash
git apply ../smart-room-buildroot-patch/smart-room.patch
```

Apply the patch only once to a fresh extraction.

### 5. Load the Buildroot Configuration

```bash
make BR2_EXTERNAL="$PWD/buildroot-external" \
    trn_raspberrypi5_defconfig
```

Verify the application source path:

```bash
make -s BR2_EXTERNAL="$PWD/buildroot-external" \
    printvars VARS=SMART_ROOM_SITE
```

Verify package dependencies:

```bash
make BR2_EXTERNAL="$PWD/buildroot-external" \
    smart-room-show-depends
```

### 6. Build the Complete System

```bash
make BR2_EXTERNAL="$PWD/buildroot-external"
```

The initial build may require internet access for
additional package downloads.

### 7. Generated Image

After successful compilation, the SD card image
is available at:

```text
output/images/sdcard.img
```

Verify its existence:

```bash
ls -lh output/images/sdcard.img
```

## Installation

1. Back up the target microSD card.
2. Open Raspberry Pi Imager.
3. Select Use Custom.
4. Select the generated sdcard.img.
5. Select the correct microSD card.
6. Write and verify the image without applying
   additional OS customization.
7. Insert the card into the powered-off Raspberry Pi 5.
8. Connect the required hardware and UART adapter.

Flashing overwrites the existing contents of the
selected storage device.

## Hardware Connections

| Component | BCM GPIO | Physical Pin |
|---|---|---|
| PIR sensor | GPIO17 | 11 |
| LED 1 | GPIO18 | 12 |
| LED 2 | GPIO19 | 35 |
| Fan relay | GPIO24 | 18 |
| BME280 SDA | GPIO2 | 3 |
| BME280 SCL | GPIO3 | 5 |
| UART TX | GPIO14 | 8 |
| UART RX | GPIO15 | 10 |
| UART GND | GND | 6 |

The BME280 uses I2C address 0x76.

## Running the Application

Connect the UART adapter and open Minicom before
powering on the Raspberry Pi.

```bash
sudo minicom -D /dev/ttyUSB0 -b 115200
```

Serial configuration:

- Baud rate: 115200
- Data bits: 8
- Parity: None
- Stop bits: 1
- Flow control: Disabled
- Terminal size: At least 80x24

Adjust the serial device path if required.

Power on the Raspberry Pi.

The Smart Room interface starts automatically
during the boot process.

The application operates locally without requiring
Wi-Fi, SSH or an internet connection.

## Startup Architecture

BusyBox init executes the startup scripts through rcS.

- S39console configures kernel console verbosity.
- S99monit initializes Monit supervision.
- Monit starts and supervises the application daemons.
- BusyBox init launches the serial user interface.

Supervised processes:

- motiond
- lightingd
- temperatured

The interface runs independently of the supervised
application processes.

## User Interface

The main menu provides:

1. System Status
2. Lighting Settings
3. Temperature Settings
4. Manual Control
5. Automatic Mode
6. Exit

## Reopening the User Interface

Selecting Exit returns the user to the Linux login prompt.

After logging in as root, reopen the interface using:

```bash
/usr/bin/smart-room-ui
```

The application daemons continue running when the
interface is closed.

## System Monitoring

Check process supervision:

```bash
monit -B -c /etc/monitrc summary
```

Check lighting runtime information:

```bash
cat /run/smart-room/lighting.state
```

Check temperature runtime information:

```bash
cat /run/smart-room/temperature.state
```

View system logs:

```bash
tail -f /var/log/messages
```

## Configuration

Application settings are stored in:

```text
/etc/smart_room.conf
```

Monit configuration:

```text
/etc/monitrc
```

Dialog appearance configuration:

```text
/etc/smart_room.dialogrc
```

## Validation Results

The patch was validated using a fresh extraction
of the original course Buildroot distribution.

The complete system was cross-compiled, written
to a microSD card and tested on a Raspberry Pi 5.

| Test | Result |
|---|---|
| Patch application on clean environment | PASS |
| Complete Buildroot compilation | PASS |
| SD card image generation | PASS |
| Binary comparison after flashing | PASS |
| Raspberry Pi 5 boot | PASS |
| Automatic interface startup | PASS |
| Monit process supervision | PASS |
| PIR motion detection | PASS |
| Hardware PWM lighting | PASS |
| Automatic dimming and shutdown | PASS |
| BME280 temperature monitoring | PASS |
| Manual lighting control | PASS |
| Manual fan control | PASS |
| Return to automatic operation | PASS |
| Continued operation after UI exit | PASS |
| Operation without Wi-Fi connectivity | PASS |

## Validation Environment

- Validation date: December 30, 2026
- Host: Oracle Linux 10 virtual machine
- Target: Raspberry Pi 5
- Buildroot: 2026.08
- Build duration: Approximately 2 hours and 49 minutes
- Generated image size: 159384064 bytes

The clean build used an application-only export of commit
`63f8c48`. The application code, configuration, Makefile and
tests remained unchanged through the repository split
(`b8909d9`) and the final application tag `v1.0.0` (`76b5466`).

## Submission Scope

The patch contains the required Buildroot integration
files and board configuration changes.

Build outputs, downloaded package directories,
personal Wi-Fi configuration and generated binaries
are excluded.

## Author

Lavy Cohen

Smart Room – Embedded Linux Final Project
