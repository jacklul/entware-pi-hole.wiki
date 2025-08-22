**This guide will configure Pi-hole to replace the firmware's DNS resolver.**

Install **Entware**: https://github.com/Entware/Entware/wiki/Install-on-Asuswrt-Merlin-firmware

**Optional but recommended:** Add `pihole` user in **USB Application -> Servers Center -> Samba**.  
_You could also use `/jffs/configs/passwd.add` and `/jffs/configs/group.add` to do this._

Install **Pi-hole** package: https://github.com/jacklul/entware-pi-hole#installation

_During the installation a random password will be generated for the web UI, you can change it with `pihole setpassword` command later._

Enable custom scripts by turning on `Enable JFFS custom scripts and configs` in **Administration -> System**.

Create `/jffs/scripts/dnsmasq.postconf`:

```bash
#!/bin/sh

[ -z "$1" ] && exit 1

# Make firmware Dnsmasq listen for DNS on non-default port (we need it for the reverse lookups)
if ! grep -q "^port=8053" "$1"; then
    sed '/^port=/ s/^/#/' -i "$1"
    sed "/^user=/a port=8053" -i "$1"
fi

# Make sure system uses Pi-hole for DNS requests
resolvconf="$(readlink -f /etc/resolv.conf)"
if ! head -n 1 "$resolvconf" | grep -q "^nameserver 127.0.0.1"; then
    sed '/127.0.0.1/d' -i "$resolvconf"
    sed '1i nameserver 127.0.0.1' -i "$resolvconf"
fi
```

Edit `/opt/etc/pihole/pihole.toml` and modify:

```toml
[dns]
  revServers = [
    "true,192.168.1.0/24,127.0.0.1#8053,lan"
  ]

# This is usually not required as /etc/hosts should already have this
#  hosts = [
#    "192.168.1.1 www.asusrouter.com"
#  ]

[webserver]
  port = "5080,[::]:5080,5443s,[::]:5443s"
```

Change `192.168.1.0/24` to match your LAN network, `lan` to match your LAN domain name and `192.168.1.1` to match your router's LAN IP address.

It is also recommended to disable NTP feature to prevent it from interfering with firmware time sync:

```toml
[ntp.ipv4]
  active = false

[ntp.ipv6]
  active = false

[ntp.sync]
  active = false
```

In your router's web UI go to **LAN -> DHCP Server** and make sure `Advertise router's IP in addition to user-specified DNS` is turned on and no other DNS server is set in that section (DNS set on the **WAN** page should be external).  
You should also disable `Forward local domain queries to upstream DNS` in **WAN -> Internet Connection**.

Start **Pi-hole** service and restart **Dnsmasq**:

```sh
/opt/etc/init.d/S65pihole-FTL start
service restart_dnsmasq
```

Access **Pi-hole**'s web UI at `asusrouter.com:5080` or `asusrouter.com:5443`.
