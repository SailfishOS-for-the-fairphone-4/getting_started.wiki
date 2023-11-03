# 1.1 Goal

By following this guide you can set up a Sailfish OS (or another Sailfish Core based) Linux system that will run on an Android device, on top of an existing Android Hardware Adaptation kernel and drivers.
This consists of:

- Sailfish Core: the GNU/Linux userspace core
- Android Hardware Adaptation (HA/HAL), consisting of:
  - Device-specific Android Kernel
  - Android base which can be:
    - LineageOS - https://wiki.lineageos.org
    - AOSP - Android Open Source Project - https://source.android.com
    - CAF - Code Aurora Forum - https://www.codeaurora.org
    - Sony Open Devices program - https://developer.sony.com/develop/open-devices
    - Vendor-specific Android base
  - Binary device drivers taken from an Android base
  - Hybris patches to the Android base
  - The libhybris interface built against the binary drivers
  - Middleware packages depending on hardware-specific plugins
  - A Qt/Wayland QPA plugin utilizing the Android hwcomposer
- Sailfish OS components

## 1.2 Development

### 1.2.1 Requirements

The development environment uses the Platform SDK, with:

* Build Tools consisting of cross-compilers (tooling) and an emulated rootfs for your device architecture (tar-get), containing device-specific headers and libraries – will also be referred as build environment through-out the document
* a HA build SDK (a minimal Ubuntu chroot required to build the Android sources)

During the HA development you’ll typically have one window/terminal using the HA build SDK where you build and work on Android code and another session using the Platform SDK where you build RPMs for the hardware adaptation.
Setting up the Platform SDK, as well as the device-specific build environment and the Ubuntu HA build chroot is described in Setting up the SDKs.
Commands and output from the Platform SDK session are indicated using `PLATFORM_SDK $` at the top of the code block, like this:

```bash
PLATFORM_SDK $
echo "run this command in the Platform SDK terminal"
```

How to enter `PLATFORM_SDK $` is explained in Setup the Platform SDK.
Commands and output from the HA build session are indicated using `HABUILD_SDK $` at the top of the code block, like this:

```bash
HABUILD_SDK $
echo "run this command in the Ubuntu HA build SDK terminal"
```

How to enter `HABUILD_SDK $` is explained in Entering Ubuntu Chroot.

---

### 1.2.2 The build area root directory

In this guide, we refer to the SDK directory hosting Platform SDK, Build Tools, and Ubuntu chroot with the environment variable `$PLATFORM_SDK_ROOT`. You need around 10GB of space in total.

### 1.2.3 Build components

There are a number of components to build; the lower level and Android related components are built in the HA build SDK; the rest are built in the Platform SDK.

- In the HA build SDK

  - a kernel
  - a hacking friendly initrd which supports various boot options
  - hybris-boot.img and hybris-recovery.img (for booting and debugging)
  - a minimal Android /system/ tree
  - modified Android parts for compatibility with libhybris and Sailfish OS (e.g. Bionic libc,
    logcat, init, . . . )
- In the Platform SDK

  - RPM packages containing all the built binaries and extracted configs
  - Hardware-specific middleware and plugins (e.g. Qt QPA plugins, PulseAudio)

For distribution, RPM packages are uploaded to a HA-specific repository. With this repository, full system imagesusing the mic utility. The mic utility is usually also run inside the Platform SDK.

## 1.3 Deployment

The hybris-boot.img (containing both the kernel and our custom initrd) is flashed to the device, while the Sailfish OS rootfs is placed in a subdirectory of the /data/ partition alongside an existing, unmodified Android system. The Sailfish OS rootfs is then used as a switchroot target with /data bind-mounted inside it for shared access to any user data


# 2.1 Mobile Device

- An Android device officially supported by LineageOS 15.1 (Android 8), 16.0 (Android 9) and 17.1 (Android 10) at the time of writing 2021-02-12. CyanogenMod versions (that are Sailfish OS-compatible) 10.1.x,11.0, 12.1, 13.0, 14.1 will require additional effort because CM has become obsolete. For more supported Android versions also check [this link](https://github.com/mer-hybris/android/branches)
    - Throughout this guide we shall use the term Android base, which will refer to the appropriate base that you are porting on: LineageOS, AOSP, CAF etc
    - We also support Sony Open Devices program, and published guidelines how to rebuild flashable images for:
        - [Xperia X (Sony AOSP 6)](https://docs.sailfishos.org/Develop/HW_Adaptation/Sailfish_X_Xperia_Android_6_Build_and_Flash/)
        - [Xperia XA2 (Sony AOSP 8)](https://docs.sailfishos.org/Develop/HW_Adaptation/Sailfish_X_Xperia_Android_8_Build_and_Flash/)
        - [Xperia 10 (Sony AOSP 9)](https://docs.sailfishos.org/Develop/HW_Adaptation/Sailfish_X_Xperia_Android_9_Build_and_Flash/)
        - [Xperia 10 II (Sony AOSP 10)](https://docs.sailfishos.org/Develop/HW_Adaptation/Sailfish_X_Xperia_Android_10_Build_and_Flash/)
        - [Xperia 10 III (Sony AOSP 11)](https://docs.sailfishos.org/Develop/HW_Adaptation/Sailfish_X_Xperia_Android_11_Build_and_Flash/)
    - Starting with Sailfish OS 3.4.0, support for 64bit ARM SFOS userspace has been added
    - Sailfish OS adaptations starting with CM 13.0 (Android 6) were constructed by running a mix of 64bit Linux Kernel and Android HAL, whilst Sailfish OS userspace was being run in the 32bit mode. Such mixed mode is still supported, but we encourage porters to switch to full 64bit ports (using Xperia 10 II as reference)
    - See [https://wiki.lineageos.org/devices](https://wiki.lineageos.org/devices) for a list of compatible devices
    - See [https://wiki.merproject.org/wiki/Adaptations/libhybris](https://wiki.merproject.org/wiki/Adaptations/libhybris) for a status list of devices already ported using HADK
    - See [https://wiki.merproject.org/wiki/Adaptations/libhybris/porters](https://wiki.merproject.org/wiki/Adaptations/libhybris/porters) for a list of ports in early stages, and their authors to contact on the IRC
    - AOSP or CAF Android base support is also possible, but we choose LineageOS for a wider range of devices. It will be up to the porter to patch an AOSP/CAF base with hybris patches. Remaining differences in using it are minimal (e.g. using the lunch command instead of breakfast)
- Means to do backup and restore of the device contents (e.g. SD card or USB cable to host computer), as well as flash recovery images to the device

## 2.2 Build Machine

-  A 64-bit x86 machine with a 64-bit Linux kernel
- Sailfish OS Platform SDK (installation explained later)
- At least 30 GiB of free disk space (20 GiB source download + more for building) for a complete Android 6 build; a minimal download and HADK build (only hardware adaptation-related components) requires slightly less space. Newer Android base versions yield increasingly bigger size requirement

# 3.0 Preparing Your Device

Verify that you can backup and restore your device and that you understand device recovery options. This is not only useful when flashing images you build with this guide, but also in case you want to reset your device to its factory state with stock Android (note that not all Android vendors provide factory images for download, so you might need to create a full backup of your running Android system and store it in a safe place before starting to erase and reflash the device with your custom builds).

## 3.1 Backup and Verify Your Device

As mentioned above, it might be helpful to backup the existing stock Android image before flashing the Android base release for the first time, as obtaining the stock image might be hard for some vendors (e.g. some stock images are only available as self-extracting .exe package for Windows) or impossible (some vendors do not provide stock images for download).

Use Android Recovery (e.g. TWRP or ClockworkMod) to:
1. Backup to SD card: system, data, boot and recovery partitions
2. Test restoring the backup (important)

> **Warning:** While backing up to internal device storage is possible for some devices, if during porting you end up overwriting that partition, your backups will be gone. In that case (and in case of devices without SD card slots), it’s better to also copy the backup data to your development machine (e.g. via adb pull in recovery). Recent versions of adb support full-device backups to a host computer using the adb backup feature.

See the [ClockworkMod Instructions](https://forum.xda-developers.com/wiki/ClockworkMod_Recovery) for additional help.

## 3.2 Flash and Test your Android base image

Flash an image that you built or obtained of your Android base, whether it’s LineageOS, CAF, AOSP, or another.
The official LineageOS flashing instructions can be found on this [LineageOS wiki page.](https://wiki.lineageos.org/devices/)
You may also want to verify that the Android base build for your device is fully functional, to avoid wasting time with hardware adaptations that have known issues. Also, your device might have some hardware defects - testing in Android verifies that all components are working correctly, so you have a functionality baseline to compare your Sailfish OS build results with.
You should at least check the following features:
- **OpenGL ES 2.0:** Use e.g. [Gears for Android](http://www.jeffboody.net/gears4android.php) to test (the hz you will get there will be max refresh rate).
- **WLAN connectivity:** Connect to an AP, ad-hoc or set up a mobile access point with your device.
- **Audio:** Headset detection, earpiece speaker, loudspeakers, etc.
- **Bluetooth:** Connect to bluetooth headsets, verify discoverability, send files.
- **NFC:** Check if NFC tags can be detected, read and/or written by the device.
- **SD/MicroSD:** Use a file manager app to see if inserted SD cards can be detected.
- **USB:** MTP, mass storage (if available) and adb access.
- **Telephony:** 2G/3G/LTE calls + data connectivity.
- **GPS:** Using [GPS Test,](https://play.google.com/store/apps/details?id=com.chartcross.gpstest) check GLONASS too; typical time to fix; AGPS.
- **Sensors:** Using [AndroSensor:](https://play.google.com/store/apps/details?id=com.fivasim.androsenso) Accelerometer, Proximity Sensor, Ambient Light Sensor, Gyroscope, Magnetometer (Compass), Hall (flip case),...
- **LEDs:** If your device has notification LEDs or keypad backlights.
- **Camera** (front and back): Also test functionality of zoom, flash, etc...
- **Buttons:** Volume up, volume down, power, camera shutter, etc...
- **Video out:** HDMI / MHL connectivity if you have the necessary adapters. TV out.
- **Screen backlight:** Suspend and backlight control, minimum and maximum brightness.
- **Battery meter:** Charge level, battery health, charging via USB (wall charger and host PC).
- **Vibration motor:** Intensity, patterns.
- **HW composer version:** check dumpsys SurfaceFlinger through ADB (see [SF Layer Debugging](bamboopuppy.com/dumpsys-surfaceflinger-layer-debugging/)).
- **Fingerprint sensor**
- **FM Radio**

We recommend that you write down the results of these tests, so you can always remember them.

# 4.1 Setting up required environment variables

Throughout this guide we will be referencing the location of your SDK, device build environment and source code. As is customary with Android hardware adaptations, the device vendor (`$VENDOR`) and device codename (`$DEVICE`) are also used, both in scripts and configuration files. **Throughout this guide as example, we’ll use Nexus 5 (lge/hammerhead for its vendor/device pair), and port it using CyanogenMod 11.0 version as the “Android base”.** Thus ensure you read the code snippets carefully and rename where appropriate for your ported device/vendor/base

Now run the following commands on your host operating system fitting for your device and setup

```bash
HOST $
cat <<'EOF' > $HOME/.hadk.env
export ANDROID_ROOT="$HOME/hadk"
export VENDOR="lge"
export DEVICE="hammerhead"
# "armv7hl" is still supported, but we encourage to have full 64bit ports
export PORT_ARCH="aarch64"
# Uncomment the next line to conveniently build all RPMs in local repo:
#alias mb2='mb2 --output-dir "${ANDROID_ROOT?}/droid-local-repo/${DEVICE?}"'
EOF
cat <<'EOF' >> $HOME/.mersdkubu.profile
function hadk() { source $HOME/.hadk.env; echo "Env setup for $DEVICE"; }
export PS1="HABUILD_SDK [\${DEVICE}] $PS1"
hadk
EOF
```

This ensures that the environment is setup correctly when you use the `ubu-chroot` command to enter the Android SDK. It also creates a function `hadk` that you can use to set or reset the environment variables.

## 4.2 Setup the Platform SDK

Instructions are found on Sailfish OS docs (“Quick start” section is enough, do not install SDK Targets yet): [https://docs.sailfishos.org/Tools/Platform_SDK/Installation/](https://docs.sailfishos.org/Tools/Platform_SDK/Installation/) 
Afterwards, temporarily leave the `PLATFORM_SDK` to top up your `~/.bashrc` with necessary commands:

```bash
PLATFORM_SDK $

exit
```

```bash
HOST $
cat <<'EOF' >> $HOME/.bashrc
if [[ $SAILFISH_SDK ]]; then
function hadk() { source $HOME/.hadk.env; echo "Env setup for $DEVICE"; }
hadk
fi
EOF

sfossdk
```
> **Warning:** With Platform SDK version 4.4.0.58 and olders you need to check the MERSDK variable instead
of SAILFISH_SDK in the above code snippet.

You’ll need some tools which are not installed into the Platform SDK by default:
- **android-tools-hadk** contains tools and utilities needed for working with the Android SDK
- **kmod** is needed by mic’s qemu to build the image
- **createrepo_c** is needed when passing local repo to mic

```bash
PLATFORM_SDK $
sudo zypper ref
sudo zypper in android-tools-hadk kmod createrepo_c
```

The minimum Platform SDK SFOS version is 4.3.0.15. Use `sdk-assistant` command to upgrade your build tools, or create from new (especially when updating from 2.x to 3.x). To check what release you are on:

```bash
PLATFORM_SDK $
# if no such file, you're on an old SDK version
cat /etc/os-release
```

More information about keeping your SDK up-to-date: [https://github.com/sailfishos/sdk-setup/blob/master/ sdk-setup/README.tips.wiki#SDK_Maintenance](https://github.com/sailfishos/sdk-setup/blob/master/sdk-setup/README.tips.wiki#SDK_Maintenance)

## 4.3 Setting up an Android Build Environment
### 4.3.1 Downloading and Unpacking Ubuntu Chroot

In order to maintain build stability, we use a Ubuntu GNU/Linux chroot environment from within the Platform SDK to build our Android source tree. For Android device ports that require OpenJDK 1.8 or newer, the following commands download and unpack the rootfs to the appropriate location:

```bash
PLATFORM_SDK $
TARBALL=ubuntu-focal-20210531-android-rootfs.tar.bz2
curl -O https://releases.sailfishos.org/ubu/$TARBALL
UBUNTU_CHROOT=$PLATFORM_SDK_ROOT/sdks/ubuntu
sudo mkdir -p $UBUNTU_CHROOT
sudo tar --numeric-owner -xjf $TARBALL -C $UBUNTU_CHROOT
```

In case you find you’re not able to gain sudo privileges inside the Ubuntu Chroot, execute the following inside
the Platform SDK:

```bash
PLATFORM_SDK $
sudo chroot $UBUNTU_CHROOT /bin/bash -c "chage -M 999999 $(id -nu 1000)"
```

### 4.3.2 Entering Ubuntu Chroot

```bash
PLATFORM_SDK $
ubu-chroot -r $PLATFORM_SDK_ROOT/sdks/ubuntu
# FIXME: Hostname resolution might fail. This error can be ignored.
# Can be fixed manually by adding the hostname to /etc/hosts
```

```bash
HABUILD_SDK $
# Now you are in the HABUILD_SDK environment
# To leave, just type `exit` or Ctrl+D, and you'll be back to the PLATFORM_SDK
```

### 4.3.3 If your port requires OpenJDK 1.7 or older
Our ubu-chroot environment is based on 20.04 LTS which provides OpenJDK 1.8 or newer.
If your Android base build requires an older Java Development Kit, please install the legacy ubu-chroot instead:

```bash
PLATFORM_SDK $
TARBALL=ubuntu-trusty-20180613-android-rootfs.tar.bz2
curl -O https://releases.sailfishos.org/ubu/$TARBALL
UBUNTU_CHROOT=$PLATFORM_SDK_ROOT/sdks/ubuntu
sudo mkdir -p $UBUNTU_CHROOT
sudo tar --numeric-owner -xjf $TARBALL -C $UBUNTU_CHROOT
```