# Welcome to the 351ELEC wiki!
## What is 351ELEC?
351ELEC is an open source firmware tailored for the Anbernic RG351P.
It is not compatible with any other handheld, and will not be in the forseeable future.

## Features
* A 64bit Firmware optimized for the RK3326 CPU and 320x480 display found in the RG351P.
* Fully Open Source with a wonderful community of users and contributors.
* An up-to-date and fresh user interface
* Optimized defaults allowing you to pick up and play
* Native support for Rumble
* A FAT32 games partition easilly accessible from Linux, Windows and MacOS.

## Installation
* Download the latest 351ELEC-RG351P.aarch64-{version}.img.gz [from this page.](https://github.com/fewtarius/351ELEC/releases/latest)
* Open your favorite image writer (we will use [balenaEtcher](https://www.balena.io/etcher/) as an example).
* Click on "select image" and select the image you've just downloaded.
* Click on "select drive" and choose your target µSD card.
* Click on "flash", make yourself a coffee, wait a bit and you're set!
Pop your µSD card into your RG351P, 351ELEC should create your games partition and reboot. You're good to go.
> ### Notes
> * As previously mentioned, 351ELEC will expand the storage and games partitions on first boot and then reboot to configure the firmware.  It's normal for this process to take a minute or two.  After setting up for the first time, subsequent boots will be much faster.
> * For access to nightly builds with the most recent bleeding edge changes, visit #releases-nightly on [our Discord server](https://github.com/fewtarius/351ELEC/wiki/_new#getting-help).

## Building from Source
Building 351ELEC from source is a fairly simple process.  It is recommended to have a minimum of 4 cores, 16GB of RAM, and an SSD with 200GB of free space.  The build environment used to develop these steps uses Ubuntu 20.04, your mileage may vary when building on other distributions.

```
sudo apt update && sudo apt upgrade

sudo apt install gcc make git unzip wget xz-utils libsdl2-dev libsdl2-mixer-dev libfreeimage-dev libfreetype6-dev libcurl4-openssl-dev rapidjson-dev libasound2-dev libgl1-mesa-dev build-essential libboost-all-dev cmake fonts-droid-fallback libvlc-dev libvlccore-dev vlc-bin texinfo premake4 golang libssl-dev curl patchelf xmlstarlet patchutils gawk gperf xfonts-utils default-jre python xsltproc libjson-perl lzop libncurses5-dev device-tree-compiler u-boot-tools rsync

git clone https://github.com/fewtarius/351ELEC.git 351ELEC  

cd 351ELEC

make clean

make world
```

The make world process will build a 32bit and 64bit userland and generate a 64bit image which will be located in 351ELEC/release.  Follow the installation steps to write your image to a microSD.

## Getting Help

If you have general questions or if you need help, join us on Discord: https://discord.gg/bmXtCt88Tz

For bug reports and feature requests, use one of the templates on the issues tab.  The more information you provide, the easier it will be to assist.  Please note that issues opened without using a form will be closed.  Please do not use the issue tracker for technical support, or your issue will be closed.
