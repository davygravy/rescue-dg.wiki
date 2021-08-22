The basic idea to remember here is that there isn't a lot to make change mtd2.  While it has 32MB of space theoretically, some of that is overhead.  A 25MB img file leaves about 3MB of space - and you don't want to encroach upon that.

Whatever you are changing, you can use the rmtrw and rmtro aliases to toggle between RW and RO.  You should always return it to RO as soon as you are doing making changes.

### Change password (!)

     passwd   # don't lock yourself out


### Set time zone:

     #  check your current time; it will be UTC by default
     date
     cd /etc
     rm TZ   #  remove the symlink to UTC
     ls -r /usr/share/zoneinfo/uclibc/*    #  get a listing of all the timezones!
     ln -s /usr/share/zoneinfo/uclibc/US/Central TZ # for instance...
     date  #  check that your time reads correctly now
    
### Change hostname
This make sense to do: `rescue` is probably to generic.  Something like `nsa320-rescue` is more useful.  If you have several devices of the same machine type, you can always choose something like `rescue-pogoplugV2-<tag>`, where \<tag> is the physical location, or the last 4 hexadecimal digits of the MAC address.

     nano /etc/hostname
     #  make your changes; save
     hostname /etc/hostname



### Add aliases



### Set up for Entware