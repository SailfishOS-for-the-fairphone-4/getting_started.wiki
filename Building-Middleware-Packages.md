# Building middleware packages

## Android Dynamic Partitions


Allows mounting Android Dynamic Partitions files on Linux. Dynamic partitions are a userspace partitioning system for Android. Using this partitioning system, you can create, resize, or destroy partitions during over-the-air (OTA) updates. With dynamic partitions, vendors no longer have to worry about the individual sizes of partitions such as system, vendor, and product. Instead, the device allocates a super partition, and sub-partitions can be sized dynamically within it.

```bash
git clone --recurse-submodules git@github.com:SailfishOS-for-the-fairphone-4/parse-android-dynparts.git hybris/parse-android-dynparts
rpm/dhd/helpers/build_packages.sh --build=hybris/parse-android-dynparts -s rpm/parse-android-dynparts.spec
```


### Hidl Audio Fix

```bash
git clone --recurse-submodules git@github.com:SailfishOS-for-the-fairphone-4/hidl_audio.git hybris/mw/hidl_audio
rpm/dhd/helpers/build_packages.sh --build=hybris/mw/hidl_audio -s rpm/hidl-audio.spec
```


### Mobile Data Fix

```bash
git clone --recurse-submodules git@github.com:mer-hybris/dummy_netd.git hybris/mw/dummy_netd
rpm/dhd/helpers/build_packages.sh --build=hybris/mw/dummy_netd -s rpm/dummy_netd.spec
```



### Fingerprint deamon

implements the DBUS API of the Jolla sailfish-fpd packge to add fingerprint support to this port. first the build enviroment is configured using envsetup.sh. Then breakfast (commonly used for Android custom ROM development) is used to prepare the build for the specific device. After the preparation, make is used to compile the software after which it will use build_package.sh to build the package.

```bash
HABUILD $

cd $ANDROID_ROOT
git clone https://github.com/b100dian/fake_crypt.git hybris/mw/fake_crypt --branch keymaster41
git clone https://github.com/sailfishos-open/sailfish-fpd-community.git hybris/mw/sailfish-fpd-community

source build/envsetup.sh
breakfast $DEVICE
make libbiometry_fp_api fake_crypt
```

```bash
PLATFORM_SDK $

hybris/mw/sailfish-fpd-community/rpm/copy-hal.sh
rpm/dhd/helpers/build_packages.sh --build=hybris/mw/sailfish-fpd-community
```


