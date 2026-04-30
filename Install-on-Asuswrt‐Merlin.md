**This guide will configure Pi-hole to replace the firmware's DNS resolver.**

1. Enable custom scripts by turning on `Enable JFFS custom scripts and configs` in **Administration -> System**.

2. Install **Entware** through [AMTM](https://diversion.ch/amtm.html) by [following the instructions on this wiki page](https://github.com/RMerl/asuswrt-merlin.ng/wiki/Entware).

3. Add `pihole` user using one of these methods:
    - Add it in **USB Application -> Servers Center -> Samba**
    - Use [custom config files](https://github.com/RMerl/asuswrt-merlin.ng/wiki/Custom-config-files) functionality to add the user directly to system files  
    _You will most likely have to reboot for the changes to take effect._
        <details><summary>Show sample config files</summary>

        `/jffs/configs/passwd.add`:

        ```txt
        pihole:x:1501:1501::/dev/null:/dev/null
        ```

        `/jffs/configs/group.add`:

        ```txt
        pihole:x:1501:
        ```

        </details>

4. Install **Pi-hole** package by [following the instructions on the main wiki page](https://github.com/jacklul/entware-pi-hole/wiki#installing-the-package).  
    _During the installation a random password will be generated for the web interface, you can change it with `pihole setpassword` command later._

5. Create `/jffs/scripts/dnsmasq.postconf`:

```bash
#!/bin/sh

[ -z "$1" ] && exit 1

# Make firmware Dnsmasq listen for DNS on non-default port (we need it for the reverse lookups)
# If this device is not a DHCP server then you may replace 8053 with 0 to disable Dnsmasq's DNS server
if ! grep -q "^port=8053" "$1"; then
    sed '/^port=/ s/^/#/' -i "$1"
    sed "/^user=/a port=8053" -i "$1"
fi

# Force firmware dnsmasq to advertise itself as DNS server via DHCP
if ! grep -q "^dhcp-option=lan,6,0.0.0.0" "$1"; then
    sed '/^dhcp-option=lan,6,/ s/^/#/' -i "$1"
    sed "/^user=/a dhcp-option=lan,6,0.0.0.0" -i "$1"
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

6. Make it executable - `chmod +x /jffs/scripts/dnsmasq.postconf`

7. Edit `/opt/etc/pihole/pihole.toml` and modify:  
    _Change `192.168.1.0/24` to match your LAN network and `lan` to match your LAN domain name._  
    _If the device you're installing on is not your DHCP server then you will also need to replace `127.0.0.1#8053` with your DHCP server IP._

```toml
[dns]
  upstreams = [ 
    "1.1.1.1",  # As an example we are using Cloudflare DNS servers here
    "1.0.0.1"   # This can also be set in the web interface -> Settings -> DNS
  ]
  port = 53
  interface = "br0"
  listeningMode = "LOCAL" # set to 'ALL' if VPN clients can't access Pi-hole DNS, ensure firewall blocks public access to the port set above
  revServers = [
    "true,192.168.1.0/24,127.0.0.1#8053,lan"
  ]

# Disable NTP feature as it may conflict with firmware's NTP server and sync
[ntp]
  [ntp.ipv4]
    active = false
  [ntp.ipv6]
    active = false
  [ntp.sync]
    active = false

[webserver]
  port = "5080,5443s"
```

8. In your router's web GUI go to **LAN -> DHCP Server** section and make sure no custom DNS server is set.  
    On the **WAN -> Internet Connection** page, make sure external DNS servers are set (or the option to obtain them from your ISP is enabled), and disable `Forward local domain queries to upstream DNS` to avoid potential DNS loop when `dns.revServers` is set.

9. Restart **Dnsmasq** and start **Pi-hole** service:

```sh
service restart_dnsmasq
/opt/etc/init.d/S65pihole-FTL start
```

> [!NOTE]
> It is possible that you will see **"dnsmasq warning: using interface lo instead"** in Pi-hole's web interface and `FTL.log` - it can be safely ignored as it only indicates that one of the interfaces is either virtual or labeled.  
> In this particular case it will be caused by **lo:0** interface created by ASUS firmware.

10. Access **Pi-hole**'s web interface at [asusrouter.com:5080](http://asusrouter.com:5080/admin) or [asusrouter.com:5443](https://asusrouter.com:5443/admin)  and [proceed to configuration](https://github.com/jacklul/entware-pi-hole/wiki#configuration).
