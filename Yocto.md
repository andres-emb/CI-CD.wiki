This section establishes the requirements to build an operating system image for the **Raspberry Pi 3 B+** from Yocto stand alone.
The process can be extrapolated for a different device by adding the necessary layers.

## Goals

Build an operating system for the Raspberry Pi 3 B+ that allows you to use the tools to manage the **I2C** interface and also use the **AWS IoT Device SDK for C++** to communicate via MQTT with **AWS IoT core**

## Get the tools

### Prerequisites
Using the latest Ubuntu image, install the following packages to be able to use Yocto tools:
```
sudo apt install gawk wget git diffstat unzip texinfo gcc build-essential chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev python3-subunit mesa-common-dev zstd liblz4-tool file locales`
sudo locale-gen en_US.UTF-8
```
Also 

### Download Poky and Meta Layers
In this project we use the `kirkstone` version from Yocto 
In the root folder of your project run the following commands
```
git clone -b kirkstone git://git.yoctoproject.org/poky.git
git clone -b kirkstone git://git.yoctoproject.org/meta-raspberrypi.git
git clone -b kirkstone git://git.openembedded.org/meta-openembedded
git clone -b kirkstone git://git.yoctoproject.org/meta-aws.git
```
To create the build folder run:
```
source poky/oe-init-build-env
```
To add the specific layers of the operating system execute:

```
bitbake-layers add-layer ../meta-openembedded/meta-oe
bitbake-layers add-layer ../meta-openembedded/meta-python
bitbake-layers add-layer ../meta-openembedded/meta-multimedia
bitbake-layers add-layer ../meta-openembedded/meta-networking
bitbake-layers add-layer ../meta-raspberrypi
bitbake-layers add-layer ../meta.a
```

The `bitbake-layers show-layers` command should show output similar to:

```
layer                 path                                      priority
==========================================================================
meta                  /home/hyde/Programming/Raspberry/Yocto/poky/meta  5
meta-poky             /home/hyde/Programming/Raspberry/Yocto/poky/meta-poky  5
meta-yocto-bsp        /home/hyde/Programming/Raspberry/Yocto/poky/meta-yocto-bsp  5
meta-oe               /home/hyde/Programming/Raspberry/Yocto/meta-openembedded/meta-oe  5
meta-python           /home/hyde/Programming/Raspberry/Yocto/meta-openembedded/meta-python  5
meta-multimedia       /home/hyde/Programming/Raspberry/Yocto/meta-openembedded/meta-multimedia  5
meta-networking       /home/hyde/Programming/Raspberry/Yocto/meta-openembedded/meta-networking  5
meta-raspberrypi      /home/hyde/Programming/Raspberry/Yocto/meta-raspberrypi  9
meta-aws              /home/hyde/Programming/Raspberry/Yocto/meta-aws  6
```

## System configuration

Inside the `build/local.conf` folder is the initial system configuration, it can be used as a template to add the necessary packages, in this case the following packages will be needed:

```
aws-iot-device-sdk-cpp-v2
openssh
ssh-pregen-hostkeys
i2c-tools
ntp
ca-certificates
```
The configuration file used for this system can be found in [CI-CD/Yocto](https://github.com/andref796/CI-CD/tree/main/Yocto)

To verify the system configuration, you can use the `bitbake core-image-base -n` command, which should produce an output similar to:
```
Loading cache: 100% |#######################################################################################################################################| Time: 0:00:00
Loaded 4041 entries from dependency cache.
NOTE: Resolving any missing task queue dependencies

Build Configuration:
BB_VERSION           = "2.0.0"
BUILD_SYS            = "x86_64-linux"
NATIVELSBSTRING      = "universal"
TARGET_SYS           = "arm-poky-linux-gnueabi"
MACHINE              = "raspberrypi3"
DISTRO               = "poky"
DISTRO_VERSION       = "4.0.10"
TUNE_FEATURES        = "arm vfp cortexa7 neon vfpv4 thumb callconvention-hard"
TARGET_FPU           = "hard"
meta                 
meta-poky            
meta-yocto-bsp       = "kirkstone:1e6f147c686a91b9a5996f529e32ee1852f946b7"
meta-oe              
meta-python          
meta-multimedia      
meta-networking      = "kirkstone:5f120a926b0fcd55cfe7565bb7ddf23661cad498"
meta-raspberrypi     = "kirkstone:43683cb14b6afc144619335b3a2353b70762ff3e"
meta-aws             = "kirkstone:7a3b82f9e7c485d9128fda92c30b1d834db86f62"

Initialising tasks: 100% |##################################################################################################################################| Time: 0:00:02
Checking sstate mirror object availability: 100% |##########################################################################################################| Time: 0:00:03
Sstate summary: Wanted 151 Local 0 Mirrors 72 Missed 79 Current 1620 (47% match, 95% complete)
NOTE: Executing Tasks
NOTE: Tasks Summary: Attempted 4354 tasks of which 4354 didn't need to be rerun and all succeeded.

```
After this you can start the package download with the command `bitbake core-image-base --runonly=fetch`

Finally, to build the image, use the `bitbake core-image-base` command.

## Load the operating system image

The output of the process can be seen in the `tmp/deploy/images/raspberrypi3/` folder.

The operating system image is located in the `core-image-base-raspberrypi3.tar.bz2` file.

To decompress it, use the `bzip2 -d -f core-image-base-raspberrypi3.wic.bz2` command, which will obtain the `core-image-base-raspberrypi3.wic` file.

Using some boot tool like [balena](https://etcher.balena.io/) you can load this image onto a microSD.

## Get the SDK

Inside the **build** folder, run the `bitbake image -c populate_sdk` command.

This command generates the `tmp/deploy/sdk` folder where the `poky-glibc-x86_64-core-image-base-cortexa7t2hf-neon-vfpv4-raspberrypi3-toolchain-4.0.10.sh` file is located.

Running this script will install the default toolchain in the `/opt/` folder, in this case `/opt/poky/4.0.10`.

Once installed, to load all the environment variables you must use the command:

`source /opt/poky/4.0.10/environment-setup-cortexa7t2hf-neon-vfpv4-poky-linux-gnueabi`

Or

`. /opt/poky/4.0.10/environment-setup-cortexa7t2hf-neon-vfpv4-poky-linux-gnueabi`

## Set the internet connection

Once the system is running, the following command must be executed to modify/add the wifi network configuration:

`wpa_passphrase “<SSID>” “<Password>” >> /etc/wpa_supplicant.conf`

Then to bring up the interface:

`ifup wlan0`

## Prebuild Archives

[Here](https://drive.google.com/drive/folders/13hiqzQsh7MsyqODqTsUsaQTXYwuUCQYV?usp=sharing) you can find the latest build of the operative system and also the sdk script.


## References


