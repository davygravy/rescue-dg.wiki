### Boot control via u-boot:
- while booted: `fw_`{`printenv`,`setenv`}
- before booting: {`printenv`,`setenv`},followed by `savenv` # to make value changes persist in NAND

#### Netconsole
uboot env setup

     # required values per device/context

     ethaddr=<xx:xx:xx:xx:xx:xx>

     ipaddr=<kirkwood device IP>

     serverip=<control/read device IP>


     # required commands/macros

     if_netconsole=ping $serverip
     
     start_netconsole=setenv ncip $serverip; setenv bootdelay 10; setenv stdin nc; setenv stdout nc; setenv stderr nc; version;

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