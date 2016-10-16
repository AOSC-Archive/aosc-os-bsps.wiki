# Install AOSC OS on Allwinner devices with SD Cards

## Requisites

* An Allwinner device (Development boards are better)
* A running AOSC OS device (other Linux distro may also work)
* A SD Card reader (USB or PCI)
* A SD Card (Class 10 or higher are recommended) **PLEASE BACK UP ALL THE DATA ON IT BEFORE INSTALLING!!!**

The following items are not required, but recommended.

* A USB Cable suitable for your device (For power supply, and for the USB Gadget support of devices with AXP20x or AXP22x PMIC)
* UART access to your device (you can refer to [Linux-sunxi Community Wiki](http://linux-sunxi.org) for more infomation)

The following items are optional and may not be used.

* A screen (usually came inside the device for tablets, and can be inserted into development boards' HDMI jack or for, some rare development boards, misc video jacks (VGA, Composite Video, etc) )

## Step 0: Know that what device it is

Get the device's AOSC Device Name according to [this page](Allwinner).

index ef3fe26..209fb1c 100644
--- a/board/sunxi/board.c
+++ b/board/sunxi/board.c
@@ -27,6 +27,7 @@ 
 #endif
 #include <asm/gpio.h>
 #include <asm/io.h>
In the following process the name will be called `$aosc_device_name`.

You should also detect whether your device's SoC supports virtualization. (Or you can just assume the SoC have no capability... AOSC OS sunxi boot's nokvm kernels are also compatible with virtualization-enabled SoCs.)

For Allwinner SoCs, the ones with Cortex-A8 won't support virtualization, but the ones with Cortex-A7/A15/A53 will support it.

If your device's AOSC Device Name starts with sun4i or sun5i (the SoC is A10/10s/13, R8), the SoC won't support virtualiztion, and you should use the nokvm kernel.

If your device's AOSC Devices Name starts with sunXi where X is a number greater than 6 (including 6), the SoC will support virtualiztion, and you can use the kvm kernel. (nokvm kernel will also work, without virtualiztion)

## Step 1: Install necessary tools on the PC

Install the needed packages on AOSC OS:

`sudo apt-get install uboot-tools sunxi-tools # sunxi-tools is not required, but highly recommended`

(Please tweak the command for different distros)

## Step 2: Prepare the SD Card

Insert the SD Card into the PC.

Use a partitioning program you like to partition it into two partitions:

* A small VFAT partition, which stores the kernel image, boot commands and device tree file. (~100M is quite enough)
* A large EXT4 partition, which stores the rootfs.

Then mkfs them.

**(The following commands will assume the SD Card to be /dev/sdx on the PC, replace the device name sdx with the real one. (If it's a USB card reader, the device name will be /dev/sdx; if it's a PCI one (usually the integrated card readers of laptops are on PCI), the device name will be /dev/mmcblkx) )**

## Step 3: Get necessary files

Two tarballs are needed for the installation:

* AOSC OS armel base tarball. The newest link when writing this wiki article is [http://repo.anthonos.org/aosc-os/os-armel/generic/aosc-os_base_armel_20160911.tar.xz](http://repo.anthonos.org/aosc-os/os-armel/generic/aosc-os_base_armel_20160911.tar.xz).
* AOSC OS sunxi boot tarball, contains files related to Allwinner Mainline booting. The newest link when writing this wiki article is [http://repo.anthonos.org/aosc-repacks/aosc-os-armel-sunxi-boot/aosc-os-armel-sunxi-boot-20161010-g4618a7f-linux-4.8.1-u-boot-2016.11-rc1.tar.xz](http://repo.anthonos.org/aosc-repacks/aosc-os-armel-sunxi-boot/aosc-os-armel-sunxi-boot-20161010-g4618a7f-linux-4.8.1-u-boot-2016.11-rc1.tar.xz) .

## Step 4: File Extraction

Mount the two partitions of SD Card. (The following commands assume that the VFAT partition is mounted to /mnt/sdx1, and the EXT4 partition is mounted to /mnt/sdx2)

### Extract the AOSC OS armel base tarball.

```
cd /mnt/sdx2
tar xvfpJ /path/to/aosc-os_base_armel_20160911.tar.xz # Please replace the path and filename with the real ones
```

### Extract the AOSC OS sunxi boot tarball

```
cd /mnt/sdx2
mkdir -p usr/lib/aosc-os-armel-sunxi-boot
cd usr/lib/aosc-os-armel-sunxi-boot
tar xvfJ /path/to/aosc-os-armel-sunxi-boot-20161010-g4618a7f-linux-4.8.1-u-boot-2016.11-rc1.tar.xz --strip-components=1 # Please replace the path and filename with the real ones
```
### Extract the needed kernel files

(If you want to enable KVM support, please ensure your SoC can support it, and replaces all the "nokvm" below with "kvm")

```
cd /mnt/sdx2
cp usr/lib/aosc-os-armel-sunxi-boot/linux-sunxi-nokvm/zImage /mnt/sdx1/
cp -r usr/lib/aosc-os-armel-sunxi-boot/linux-sunxi-nokvm/modules usr/lib/
cp usr/lib/aosc-os-armel-sunxi-boot/dtb-$aosc_device_name/dtb.dtb /mnt/sdx1/
```

## Step 5: (Optional) Enable auxiliary functions of the system

### Change the hostname

```
cd /mnt/sdx2
echo yourhostname > etc/hostname # Change "yourhostname" with the hostname you want to use for this device
```

### Enable a USB Gadget at startup

See [USB Gadgets](USB Gadgets) for more infomation.

It's strongly recommended to enable g_serial or g_cdc gadget if the device is a tablet.

```
cd /mnt/sdx2
echo g_serial > etc/modules-load.d/usb_gadget.conf # Replace it with the gadget module's name
```

## Step 6: Install U-Boot

```
cd /mnt/sdx2
dd if=usr/lib/aosc-os-armel-sunxi-boot/u-boot-$aosc_device_name/u-boot-sunxi-with-spl.bin of=/dev/sdx bs=1024 seek=8 # Please replace the device node name with the real one
cd /mnt/sdx1
# The following boot commands can boot up successfully on many many devices, but if your device have some problems, you should tell us
cat > boot.cmd << EOF
setenv bootargs console=ttyS0,115200 panic=5 console=ttyUSB0 console=tty0 console=ttyGS0 rootwait root=/dev/mmcblk0p2 earlyprintk
load mmc 0:1 0x43000000 dtb.dtb
load mmc 0:1 0x42000000 zImage
bootz 0x42000000 - 0x43000000
EOF
mkimage -C none -A arm -T script -d boot.cmd boot.scr
```

## Step 6: Rock-n-Roll

Unmount all partitions, eject the card reader (if the reader supports eject command), and move the SD card to the Allwinner device's SD slot.

Then boot up the device.

## Tested Devices

- @Icenowy has tested the instructions on sun4i-a10-cubieboard, sun6i-a31s-colorfly-e708-q1, sun8i-a33-q8, sun8i-h3-orangepi-one boards.