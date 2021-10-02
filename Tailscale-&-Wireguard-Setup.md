Wireguard is already built-in, so we just need to implement Tailscale for ease of setup.

Install tailscale via Entware

```
opkg update
opkg install tailscale
rmtrw
Emtrw
/opt/etc/init.d/S??tailscaled start
tailscale up &
```

TO DO: 
1. fix so that a minimal part of mtd2 and mtd3 need to be RW.
2. check 2FA setup and ensure that it is persistent
3. should webif for tailscale be visible?  to whom?

