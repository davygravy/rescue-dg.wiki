### Uboot environment:

#### location 
- defined in rootfs at /etc/fw_env.config
```
# MTD device name	Device offset	Env. size	Flash sector size	Number of sectors 
/dev/mtd0 0xc0000 0x20000 0x20000
# stock layout may differ for ppv4, nsa3xx, etc.
```

#### r/w access
- while booted: `fw_`{`printenv`,`setenv`}
- before booting: {`printenv`,`setenv`},followed by `savenv` # to make value changes persist in NAND
- dumping contents:
   - to text file :  `fw_printenv > current_envs.txt`
   - to img file  :

- restoring contents:
   - from text file :  
   - from img file:  
   ```                  
    cd <location of  uboot.2016.05-tld-1.environment.img>
    ## go no further until uboot.environment.img file is confirmed
    /usr/sbin/flash_erase /dev/mtd0 0xc0000 1
    /usr/sbin/nandwrite -s 786432 /dev/mtd0 uboot.2016.05-tld-1.environment.img
    ## be sure to restore ethaddr, mtdparts, ipaddr and any device-specific values before going further
    ```

### Boot control via u-boot:
#### Netconsole
uboot env setup

     # required values per device/context
     ethaddr=xx:xx:xx:xx:xx:xx
     ipaddr=<kirkwood device IP>
     serverip=<control/read device IP>


     # required commands/macros
     if_netconsole=ping $serverip
     start_netconsole=setenv ncip $serverip; setenv bootdelay 10; setenv stdin nc; setenv stdout nc; setenv stderr nc; version;
     preboot_nc=setenv nc_ready 0; for pingstat in 1 2 3 4 5; do; sleep 1; if run if_netconsole; then setenv nc_ready 1; fi; done; if test $nc_ready -eq 1; then run start_netconsole; fi
     ####>>>  replace `pingstat in 1 2 3 4 5` with `pingstat in 1 2` for faster boot if $serverip is not up
     preboot=run if_netconsole start_netconsole
     
on controlling/reading host (on same subnet as kw device):

     nc -l -u -p 6666

After rebooting/power-on, within a few seconds you should see:

>     U-Boot 2017.07-tld-1 (Sep 05 2017 - 00:34:01 -0700) 
>     Pogoplug V4 
>     gcc (Debian 6.3.0-18) 6.3.0 20170516 
>     GNU ld (GNU Binutils for Debian) 2.28 
>     Hit any key to stop autoboot:  9  
>      0  
>     Pogov4>



---
#### Serial
uboot env setup:



On your host from which you'll be controlling the Kirkwood device, assuming picocom usage with a serial/USB adapter, issue:

`sudo picocom -b 115200 /dev/ttyUSB0`


---

