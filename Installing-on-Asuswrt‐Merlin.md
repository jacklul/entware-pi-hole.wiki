Install **Entware**: https://github.com/Entware/Entware/wiki/Install-on-Asuswrt-Merlin-firmware

Optional but recommended for security:  
Add `pihole` user in **USB Application -> Servers Center -> Samba**.  
_You could also use `/jffs/configs/passwd.add` and `/jffs/configs/group.add` to do this._

Install **Pi-hole** package: https://github.com/jacklul/entware-pi-hole#installation

_During the installation a random password will be generated for the web UI, you can change it with `pihole setpassword` command later._

Enable custom scripts by turning on `Enable JFFS custom scripts and configs` in **Administration -> System**.

Create `/jffs/scripts/dnsmasq.postconf`:

```bash
#!/bin/sh
# If sed command with '\n' in it fails try changing shebang to '/usr/bin/env bash'

# Make firmware dnsmasq listen for DNS on non-default port (we need it for the reverse lookups)
if ! grep -q "^port=8053" "$1"; then
    sed '/^port=/ s/^/#/' -i "$1"
    sed "/^user=/{n;s/^/port=8053\n/}" -i "$1"
fi

# Let Pi-hole handle caching
sed '/^cache-size=/ s/^/#/' -i "$1"

# Make sure system uses Pi-hole for DNS requests
if ! head -n 1 /tmp/resolv.conf | grep -q "^nameserver 127.0.0.1"; then
    sed '/127.0.0.1/d' -i /tmp/resolv.conf
    sed '1i nameserver 127.0.0.1' -i /tmp/resolv.conf
fi
```

Edit `/opt/etc/pihole/pihole.toml` and modify:

```toml
[dns]
  revServers = [
    "true,192.168.1.0/24,127.0.0.1#8053,lan"
  ]

# this usually is not required as /etc/hosts should already have this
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

Restart services:

```sh
service restart_dnsmasq
/opt/etc/init.d/S65pihole-FTL restart
```

Access **Pi-hole**'s web UI at `asusrouter.com:5080` or `asusrouter.com:5443`.
