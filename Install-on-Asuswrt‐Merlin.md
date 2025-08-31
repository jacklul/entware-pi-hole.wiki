**This guide will configure Pi-hole to replace the firmware's DNS resolver.**

1. Install **Entware**: https://github.com/Entware/Entware/wiki/Install-on-Asuswrt-Merlin-firmware

2. Add `pihole` user in **USB Application -> Servers Center -> Samba**.  
_Alternatively, you could also use `/jffs/configs/passwd.add` and `/jffs/configs/group.add` ([look here for help](https://github.com/RMerl/asuswrt-merlin.ng/wiki/Custom-config-files))._

3. Install **Pi-hole** package: https://github.com/jacklul/entware-pi-hole/wiki#installation  
    _During the installation a random password will be generated for the web UI, you can change it with `pihole setpassword` command later._

4. Enable custom scripts by turning on `Enable JFFS custom scripts and configs` in **Administration -> System**.

5. Create `/jffs/scripts/dnsmasq.postconf`:

```bash
#!/bin/sh

[ -z "$1" ] && exit 1

# Make firmware Dnsmasq listen for DNS on non-default port (we need it for the reverse lookups)
if ! grep -q "^port=8053" "$1"; then
    sed '/^port=/ s/^/#/' -i "$1"
    sed "/^user=/a port=8053" -i "$1"
fi

# Make sure system uses Pi-hole for DNS requests
# This is optional, you can skip it if you don't want software
# and addons installed on the router to query Pi-hole
resolvconf="$(readlink -f /etc/resolv.conf)"
if ! head -n 1 "$resolvconf" | grep -q "^nameserver 127.0.0.1"; then
    sed '/127.0.0.1/d' -i "$resolvconf"
    sed '1i nameserver 127.0.0.1' -i "$resolvconf"
fi
```

6. Edit `/opt/etc/pihole/pihole.toml` and modify:  
    _Change `192.168.1.0/24` to match your LAN network and `lan` to match your LAN domain name._

```toml
[dns]
  upstreams = [ 
    "1.1.1.1",  # As an example we are using Cloudflare DNS servers here
    "1.0.0.1"   # This can be changed in the web UI -> Settings -> DNS
  ]
  port = 53
  interface = ""
  listeningMode = "LOCAL" # set to 'ALL' if VPN clients can't access Pi-hole DNS, ensure firewall blocks public access to the port set above
  revServers = [
    "true,192.168.1.0/24,127.0.0.1#8053,lan"
  ]

[webserver]
  port = "5080,5443s"
```

> [!NOTE]
> **It is also recommended to apply settings from [this section](https://github.com/jacklul/entware-pi-hole/wiki#recommendations).**

7. In your router's web UI go to **LAN -> DHCP Server** and make sure `Advertise router's IP in addition to user-specified DNS` is turned on and no other DNS server is set in that section (DNS set on the **WAN** page should be external).  
    You should also disable `Forward local domain queries to upstream DNS` in **WAN -> Internet Connection** as it can create a DNS loop `dns.revServers` set.

8. Restart **Dnsmasq** and start **Pi-hole** service:

```sh
service restart_dnsmasq
/opt/etc/init.d/S65pihole-FTL start
```

> [!NOTE]
> It is possible that you will see **"dnsmasq warning: using interface lo instead"** in Pi-hole's web interface and `FTL.log` - it can be safely ignored as it only indicates that one of the interfaces is either virtual or labeled.  
> In this particular case it will be **lo:0** created by ASUS firmware.

9. Access **Pi-hole**'s web UI at `asusrouter.com:5080` or `asusrouter.com:5443`.

To make [pi.hole](http://pi.hole) domain work, please see [this guide](./Using-dedicated-IP-for-the-web-UI).