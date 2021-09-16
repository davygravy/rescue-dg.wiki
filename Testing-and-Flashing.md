## Testing and Flashing

### Mode of Use
1. Build or download tarball for your machid/machine-type, install on USB stick.
2. Make a few minor uboot environment changes.
3. Boot the USB rescue rootfs to thoroughly test out the kernel, rootfs and uboot environment on your device.
4. If all looks good and as you expect, write the flash_images to NAND on your device. 

### Assumptions & Set up USB stick:
- you have a working device pogoplug V2/V4 ,goflex, nsa320, etc. that boots into Debian (other distros should work, but you may have to modify the uboot env alterations below)
- your device has a __working internet connection__
- you can control uboot in your device via __netconsole__ (good) or __serial__ (better)
- you have the __rootfs-USB-kirkwood-\<machid>.tar__ for you device
- you've prepared a USB stick with 1st partition (/dev/sdX1) of at least 300MB, gpt partition map, and proper contents
	- __partition name__ = rescue-usb : this can be set with __gdisk__, option 'c'; PARTLABEL is referenced in the boot commandline
	- __ext3 format__ : note that we are NOT using the filesystem label (I'm not using LABEL here; you can, but then adjust the commandline)
	- __untar__ the contents of the tarball; sync; sync; umount
	- __unmount__ cleanly
	- NOTE : The PARTLABEL specification for /dev/sdX1 along with the command below 'rescue-usb_bootcmd' ensure that boot commands used here will not collide with your normal booting process and uboot environment.

### Alterations to uboot environment for booting rescue-dg from USB and NAND
Prep: Boot into Debian on your device (or your current working system) and make a backup copy of your current environmental variables.

    cd /tmp
    hostname
    date +'%F-%T'
    # inspect the last two for sanity
    
    fw_printenv > uboot_env_backup-`hostname`-`(date +'%F-%T' | sed  's/[:]//g')`.txt
    
    # yields something like: 
    # uboot_env_backup-nsa320-rescue-2021-08-18-102242.txt
    
    ls uboot_env*  # inspect the filename for accuracy
    scp uboot_env* user@<ipaddress-of-host-for-safekeeping>:/path/to/safekeeping-directory/
    
    # on the host-for-safekeeping, check to see that you indeed do have a copy


Change uboot environment (assuming [bodhi's 2016 values](https://www.dropbox.com/s/4smmw2wr4ugayz9/uboot.2016.05-tld-1.environment.bodhi.tar) - see text file - these are the values used in his standard uboot install) :
You need have 5 values defined:
1.  a boot command for the NAND rescue
2.  proper boot arguments for booting the NAND rescue
3.  in the global 'bootcmd', a fail-over provision for the NAND rescue (idea: if ide/usb/mmc booting fails, the device will boot NAND rescue)
4.  a flag indicating that rescue is installed in NAND
5.  a special command to boot the USB-rescue-dg image (idea: boot into this and test it on your device, make sure it works properly for you, then and only then consider flashing the rescue-dg kernel and rootfs for your device into its NAND)


From Debian or another linux environment, execute the following:

	fw_setenv rescue_bootcmd 'if test $rescue_installed -eq 1; then run rescue_set_bootargs; nand read.e 0x800000 0x100000 0x400000; bootm 0x800000; else run pogo_bootcmd; fi'
	
	fw_setenv rescue_set_bootargs 'setenv bootargs console=ttyS0,115200 ubi.mtd=2 root=ubi0:rootfs ro rootfstype=ubifs $mtdparts $rescue_custom_params'
	
	fw_setenv bootcmd 'run bootcmd_uenv; run scan_disk; run set_bootargs; run bootcmd_exec; run rescue_bootcmd'
	
	fw_setenv rescue_installed 1
	
	fw_setenv rescue-usb_bootcmd 'usb reset; run scan_disk; setenv bootargs "console=ttyS0,115200 root=PARTLABEL=rescue-usb rootdelay=10 rw rootfstype=ext3 $mtdparts" ; mw 0x800000 0 1; ext2load usb 0:1 0x800000 /boot/uImage; bootm 0x800000; bootdelay=15'


__NOTE 1__:  The USB  command 'rescue-usb_bootcmd' is structured in a way that ensures your device will not boot the rescue-usb stick unless explicitly asked to.  The command should also not collide or interfere with any other commands or variables that you may have defined.

__NOTE 2__:	 The fw_setenv commands can be performed similarly at the uboot prompt, using 'setenv' instead of 'fw_setenv'.   In this situation, remember to perform a 'saveenv' at the end to make the 5 values persistent across power off/on.


__COMMENT__: In the 'rescue_bootcmd', the last statement references 'pogo_bootcmd'.  This probably won't work anymore, as the original pogoplug NAND rootfs image is most likely removed from your device.  I left it in anyway.


For a sanity check, use `fw_print <value_name>` to print each env var value out and inspect the values.

### Boot USB stick and test everything

Once you have confirmed the above values, power down the device with `halt`; remove all USB devices except for the `rescue-usb` USB drive that you just prepared.  Power up and interrupt the boot process;  at the uboot prompt, enter and execute the following command:

    run rescue-usb_bootcmd

\#  Sample output: 

    NSA320> run rescue-usb_bootcmd
    starting USB...
    USB0:   USB EHCI 1.005.6.5-kirkwood-tld-1-rescu Created: 2021-08-17     4:31:44 UTC Image Type: ARM Linux
    scanning bus 0 for devices... 3 USB Device(s) found
           scanning usb for storage devices... 
    Use USB retry period from the environment: 15 second(s)
    1 Storage Device(s) found
    3499329 bytes read in 1072 ms (3.1 MiB/s)
    ** File not found /boot/uInitrd **
    ## Booting kernel from Legacy Image at 00800000 ...
       Image Name:   Linux-5.6.5-kirkwood-tld-1-rescu
       Created:      2021-08-17   4:31:44 UTC
       Image Type:   ARM Linux Kernel Image (uncompressed)
       Data Size:    3499265 Bytes = 3.3 MiB
       Load Address: 00008000
       Entry Point:  00008000
       Verifying Checksum ... OK
       Loading Kernel Image ... OK

    Starting kernel ...





and __if__ you have __serial__ access you will see : 

    [    0.000000][    T0] Booting Linux on physical CPU 0x0
    [    0.000000][    T0] Linux version 5.6.5-kirkwood-tld-1-rescue   (davidpurdy@MacProDebian) (gcc version 9.3.0 (Buildroot 2021.05)) #2 Mon     Aug 16 23:31:12 CDT 2021
    [    0.000000][    T0] CPU: Feroceon 88FR131 [56251311] revision 1 (ARMv5TE), cr=0005397f
    [    0.000000][    T0] CPU: VIVT data cache, VIVT instruction cache
    [    0.000000][    T0] OF: fdt: Machine model: Zyxel NSA320

    ...

    [    0.195494][    T1] printk: console [ttyS0] disabled
    [    0.195580][    T1] f1012000.serial: ttyS0 at MMIO 0xf1012000 (irq = 26, base_baud = 12500000) is a 16550A
    [    0.737239][    T1] printk: console [ttyS0] enabled
    [    0.743623][    T1] sata_mv f1080000.sata: slots 32 ports 2
    [    0.752564][    T1] scsi host0: sata_mv
    [    0.756928][    T1] scsi host1: sata_mv
    [    0.761023][    T1] ata1: SATA max UDMA/133 irq 33
    [    0.765860][    T1] ata2: SATA max UDMA/133 irq 33
    [    0.771345][    T1] nand: device found, Manufacturer ID: 0xec, Chip ID: 0xf1
    [    0.778450][    T1] nand: Samsung NAND 128MiB 3,3V 8-bit
    [    0.783801][    T1] nand: 128 MiB, SLC, erase size: 128 KiB, page size: 2048, OOB size: 64
    [    0.792118][    T1] Scanning device for bad blocks
    [    0.825747][    T1] Bad eraseblock 299 at 0x000002560000
    [    0.834600][    T1] Bad eraseblock 336 at 0x000002a00000
    [    0.841615][    T1] Bad eraseblock 354 at 0x000002c40000
    [    0.852771][    T1] Bad eraseblock 415 at 0x0000033e0000
    [    0.871614][    T1] Bad eraseblock 556 at 0x000004580000
    [    0.879315][    T1] Bad eraseblock 581 at 0x0000048a0000
    [    0.927162][    T1] 4 cmdlinepart partitions found on MTD device orion_nand
    [    0.934167][    T1] Creating 4 MTD partitions on "orion_nand":
    [    0.940028][    T1] 0x000000000000-0x000000100000 : "u-boot"
    [    0.946881][    T1] 0x000000100000-0x000000500000 : "uImage"
    [    0.953521][    T1] 0x000000500000-0x000002500000 : "rootfs"
    [    0.960182][    T1] 0x000002500000-0x000008000000 : "data"

    ...

    [   31.954281][    C0] random: crng init done
    [   31.958408][    C0] random: 1 urandom warning(s) missed due to ratelimiting
                               
    ============================================= 
    Kirkwood SoC Rescue System
    kirkwood-nsa320__2021-08-16-233306
    ============================================= 
                               
    nsa320-rescue-usb login:

The `user:password` combination is `root:root`.  This isn't secure, and you should change it at your convenience using `passwd`.

The rescue-usb rootfs is essentially the same NAND rootfs that will be burned into NAND flash: same directory structure and binaries.  Confirm that your ports (eg. ethernet, USB, SATA and MMC) work as expected. The following are included:

 - kernel 5.6.5 [uImage has dtb appended, hence each machid has its own tarball; this is for both safety/testing and ease (no separate dtb to flash in, ie. 2 flashes instead of three; the kernel gets flashed into mtd1, but the modules are with the rootfs in mtd2]
 - network utilities and apps: `dropbear`, `ntpd`, `wget` [ works with https ], etc`
 - `fdisk` and `gdisk`
 - `e2fsprogs` (not the busybox version)
 - `mtd-utils` (`nandwrite`, `ubi*`, etc)
 - `ntfs` and `dosfs` utils
 - `nfs utils`
 - `ddrescue`
 - `rsync`
 - `nano`
 - `avahi` (device will advertise ssh service by its name rescue.local)
 - `screen`
 - `busybox` (with a wide array of functions)
 - `usbmount` (make sure you `killall usbmount` and unmount before using gdisk/fdisk/mkfs.*)
 - ...more...


Check over the function of {any,every}thing: make sure that you can:
- control the boot process with serial and/or netconsole,
- still boot by USB/SATA/MMC to your regular rootfs,
- use `fw_printenv` and `fw_setenv` to read and alter your uboot environment values, 
- reach the internet (ex: `ping ntp.org`), 
- rule out any critical errors visible in `dmesg`.

If you are sure and satisfied with functions, binaries and the like,then you can consider flashing the uImage and rootfs.

###	FLASHING


#### __STOP__: 
1.  __Proceed with caution.___ Flashing has some inherent risks.  Go on only at your own risk and remedy. NEVER flash until you've completely understood what you are doing, and never flash over your bootloader (uboot) in mtd0.  You have been warned. 

2. __Also check for "Bad Blocks" in NAND flash.__  The Doozan Forums have the definitive writeup/thread on how to deal with the problem of bad flash blocks.  If you do have some bad blocks, your mtdparts can be altered to adjust for lost space in NAND flash, to some extent.

3. __Check your flash (mtdparts) layout.__  If you are using a flash layout different from the standard Pogoplug V2, then you’ll need to modify the directions below. 

\#  checking the location of the correct flash images:

	cd /flash_images/
	ls



Make sure you see the uImage file that contains your device's name as part of its filename.  In the sample below, the machid or device name is `nsa320`. Make sure both the `uImage` kernel and rootfs images are accessible. 

\#  sample output:

    ls
    rootfs-mtd2.img                  uImage.kirkwood-nsa320-mtd1.img

\#  querying the mtd structure:

    mtdinfo -a

\#  sample output: 

    Count of MTD devices:           4
    Present MTD devices:            mtd0, mtd1, mtd2, mtd3
    Sysfs interface supported:      yes
    
    mtd0
    Name:                           u-boot
    Type:                           nand
    Eraseblock size:                131072 bytes, 128.0 KiB
    Amount of eraseblocks:          8 (1048576 bytes, 1024.0 KiB)
    Minimum input/output unit size: 2048 bytes
    Sub-page size:                  512 bytes
    OOB size:                       64 bytes
    Character device major/minor:   90:0
    Bad blocks are allowed:         true
    Device is writable:             true
    
    mtd1
    Name:                           uImage
    Type:                           nand
    Eraseblock size:                131072 bytes, 128.0 KiB
    Amount of eraseblocks:          32 (4194304 bytes, 4.0 MiB)
    Minimum input/output unit size: 2048 bytes
    Sub-page size:                  512 bytes
    OOB size:                       64 bytes
    Character device major/minor:   90:2
    Bad blocks are allowed:         true
    Device is writable:             true
    
    mtd2
    Name:                           rootfs
    Type:                           nand
    Eraseblock size:                131072 bytes, 128.0 KiB
    Amount of eraseblocks:          256 (33554432 bytes, 32.0 MiB)
    Minimum input/output unit size: 2048 bytes
    Sub-page size:                  512 bytes
    OOB size:                       64 bytes
    Character device major/minor:   90:4
    Bad blocks are allowed:         true
    Device is writable:             true
    ...


\#  mtd1  uImage __commands:__

    flash_erase /dev/mtd1 0x0 0
    nandwrite /dev/mtd1 uImage<your device machid variant name>.img

\#  sample output:

    >flash_erase /dev/mtd1 0x0 0
    Erasing 128 Kibyte @ 3e0000 -- 100 % complete 

    >nandwrite /dev/mtd1 uImage<your device machid variant name>.img  
    >#careful here! must have image that matches your machid
    Writing data to block 0 at offset 0x0
    Writing data to block 1 at offset 0x20000
    ...
    Writing data to block 26 at offset 0x340000
    Writing data to block 27 at offset 0x360000

\#  mtd2 rootfs __commands__:

	flash_erase /dev/mtd2 0x0 0
	ubiformat /dev/mtd2 -s 512 -f rootfs-mtd2.img -y
	
\#  sample output:
    
	>flash_erase /dev/mtd2 0x0 0
	Erasing 128 Kibyte @ 1fe0000 -- 100 % complete
	
	>ubiformat /dev/mtd2 -s 512 -f rootfs-mtd2.img -y
	ubiformat: mtd2 (nand), size 33554432 bytes (32.0 MiB), 256 	eraseblocks of 131072 bytes (128.0 KiB), min. I/O size 2048 bytes
	libscan: scanning eraseblock 255 -- 100 % complete  
	ubiformat: 256 eraseblocks are supposedly empty
	ubiformat: flashing eraseblock 212 -- 100 % complete  
	ubiformat: formatting eraseblock 255 -- 100 % complete  


You can now reboot into rescue-dg, but you'll need to  __EITHER__:
   - A. remove all removable media (USB, MMC, SATA drives) __OR__
   - B. stop the boot process at the uboot prompt and execute:

	run rescue_bootcmd

Booting completely will take 2-3 minutes the first time, since `dropbear` has to generate 3 crypto keys.  After a completed and successful boot, you should be  able to locate your device with `avahi-browse`, at rescue.local.

The `user:password` combination is, as before; `root:root`. It makes sense to change your password to something secure.

By default, the ubifs rootfs is read-only.  You can toggle between RW and RO by using the built-in aliases `rmtrw` and `rmtro`.  Be aware that you should leave it in RO unless you are making a critical edit.


