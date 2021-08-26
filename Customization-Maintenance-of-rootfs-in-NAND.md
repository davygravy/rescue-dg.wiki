The basic idea to remember here is that there isn't a lot to make change mtd2.  While it has 32MB of space theoretically, some of that is overhead.  A 26MB img file leaves about 3MB of space - and you don't want to encroach upon that.

Whatever you are changing, you can use the rmtrw and rmtro aliases to toggle between RW and RO.  You should always return it to RO as soon as you are doing making changes.

---

### Change password (!)

     passwd   # don't lock yourself out

---

### Set time zone:

     #  check your current time; it will be UTC by default
     date
     cd /etc
     rm TZ   #  remove the symlink to UTC
     ls -r /usr/share/zoneinfo/uclibc/*    #  get a listing of all the timezones!
     ln -s /usr/share/zoneinfo/uclibc/US/Central TZ # for instance...
     date  #  check that your time reads correctly now
---    

### Change hostname
This make sense to do: `rescue` is probably to generic.  Something like `nsa320-rescue` is more useful.  If you have several devices of the same machine type, you can always choose something like `rescue-pogoplugV2-<tag>`, where \<tag> is the physical location, or the last 4 hexadecimal digits of the MAC address.

     nano /etc/hostname
     #  make your changes; save
     hostname /etc/hostname


---

### Add aliases


---
### Set up for Entware



---

### Update CA Certificates
####  Experimental/Caution! : this should not need to be done frequently.

```###	Build them w/ BR  and and then create a tar archive of them...:
# 	assuming build dir show below
cd $HOME/Buildroot/buildroot-2021.05/output/target/
tar cf cacerts.tar  etc/ssl/certs/* usr/share/ca-certificates/mozilla/* 
mv cacerts.tar ~/Desktop/cacerts.tar
cd ~/Desktop/
scp cacerts.tar root@rescue.local:/tmp/

###	OR you can copy them from a working linux installation..:
# assuming /etc/ssl/certs/* are symlinked as in Debian, pointing to /usr/share/ca-certificates/mozzila/*

cd /
tar cf cacerts.tar  etc/ssl/certs/* usr/share/ca-certificates/mozilla/* 
mv cacerts.tar ~/Desktop/cacerts.tar
cd ~/Desktop/
scp cacerts.tar root@rescue.local:/tmp/


### Another option is that you could re-package ca-certificates from Entware
#	In any case, openssl isn't available on-board, so the processing/hashing needs to be
#	done externally.





###	Do you have enough free space in mtd2 NAND?
df -h
### Be cautious about going further if you don't have adequate space in NAND...


###	On device:
# 	clear out the old certs and the symlinks
cd /usr/share/ca-certificates/mozilla
rm  -r /usr/share/ca-certificates/mozilla/*
cd /etc/ssl/certs
rm -r  /etc/ssl/certs/*
sync


#  untar the new certs and symlinks
cd /
tar xvf /tmp/cacerts.tar 
#	confirm function with a email test, etc.
#	then finish by removing the cacerts.tar archive
rm /tmp/cacerts.tar
```
