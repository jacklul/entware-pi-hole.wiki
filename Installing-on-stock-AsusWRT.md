This method utilizes scripts from [jacklul/asuswrt-scripts](https://github.com/jacklul/asuswrt-scripts) repository.  

Install main startup script: https://github.com/jacklul/asuswrt-scripts#installation   
Read the warning carefully and apply [mentioned workaround](https://github.com/jacklul/asuswrt-scripts/tree/master/asusware-usbmount) when needed.

Install required scripts:

```sh
curl -fsSL "https://raw.githubusercontent.com/jacklul/asuswrt-scripts/master/scripts/entware.sh" -o /jffs/scripts/entware.sh
curl -fsSL "https://raw.githubusercontent.com/jacklul/asuswrt-scripts/master/scripts/custom-configs.sh" -o /jffs/scripts/custom-configs.sh
curl -fsSL "https://raw.githubusercontent.com/jacklul/asuswrt-scripts/master/scripts/hotplug-event.sh" -o /jffs/scripts/hotplug-event.sh
curl -fsSL "https://raw.githubusercontent.com/jacklul/asuswrt-scripts/master/scripts/service-event.sh" -o /jffs/scripts/service-event.sh
chmod +x /jffs/scripts/*.sh
```

Plug your USB storage to your router if you didn't already.

Install **Entware**:

```sh
/jffs/scripts/entware.sh install /tmp/mnt/sda
# replace /tmp/mnt/sda with the actual path to mounted storage!
```

~~Optional but recommended for security:  
Add `pihole` user in **USB Application -> Servers Center -> Samba**.~~  
_This is no longer necessary, it can now run as `nobody` user._

Install **Pi-hole** package: https://github.com/jacklul/entware-pi-hole#installation

_During the installation a random password will be generated for the web UI, you can change it with `pihole setpassword` command later._

Create `/jffs/scripts/dnsmasq.postconf`:

```bash
#!/bin/sh

# Ignore firmware defined servers
sed '/^resolv-file=/ s/^/#/' -i "$1"
sed '/^servers-file=/ s/^/#/' -i "$1"
sed '/^server=/ s/^/#/' -i "$1"

# Pi-hole's Local DNS feature won't work with this option
sed '/^stop-dns-rebind/ s/^/#/' -i "$1"

# Let Pi-hole handle DNSSEC if needed
sed '/^dnssec/ s/^/#/' -i "$1"
sed '/^trust-anchor/ s/^/#/' -i "$1"
sed '/^proxy-dnssec/ s/^/#/' -i "$1"

# Let Pi-hole handle caching
sed '/^cache-size=/ s/^/#/' -i "$1"

# Define server to forward queries to
sed "/^user=/a server=127.0.0.1#5053" -i "$1"

# Prevent the router from forwarding local lookups further
! grep -q "^bogus-priv" "$1" && sed "/^server=/a bogus-priv" -i "$1"
! grep -q "^domain-needed" "$1" && sed "/^server=/a domain-needed" -i "$1"

# Forward origin IP and MAC address
sed "/^server=/a add-subnet=32,128" -i "$1"
sed "/^server=/a add-mac=text" -i "$1"

# Make sure system uses Pi-hole for DNS requests
if ! head -n 1 /tmp/resolv.conf | grep -q "^nameserver 127.0.0.1"; then
    sed '/127.0.0.1/d' -i /tmp/resolv.conf
    sed '1i nameserver 127.0.0.1' -i /tmp/resolv.conf
fi
```

Edit `/opt/etc/pihole/pihole.toml` and modify:

```toml
[dns]
  port = 5053
  interface = "lo"
  listeningMode = "BIND"
  revServers = [
    "true,192.168.1.0/24,127.0.0.1#53,lan"
  ]

[webserver]
  port = "5080,[::]:5080,5443s,[::]:5443s"

[misc]
  dnsmasq_lines = [
    "strip-subnet",
    "strip-mac"
  ]
```

Change `192.168.1.0/24` to match your LAN network and `lan` to match your LAN domain name.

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

**Warning**: If you intend to add domains to Pi-hole's Local DNS that include your LAN domain name, be aware that **Dnsmasq** will not forward queries for those domains.  
You can add the following to `/jffs/scripts/dnsmasq.postconf` script to parse Pi-hole's configuration and add those domains automatically to **Dnsmasq** config:

```bash
local_domain="$(grep '^domain=' "$1" | cut -d'=' -f2)"
if [ -n "$local_domain" ]; then
    sed -n '/^[[:space:]]\+hosts = \[/,/\]/{/\[/d;/\]/d;p}' /opt/etc/pihole/pihole.toml | \
        awk -F '"' '{split($2, a, " "); if (a[1] != "" && a[2] != "") print "address=/" a[2] "/" a[1]}' | \
            grep -F ".$local_domain/" >> "$1" 
fi
```

Start everything up:

```sh
/jffs/scripts/hotplug-event.sh start
/jffs/scripts/service-event.sh start
/jffs/scripts/custom-configs.sh start
/opt/etc/init.d/S65pihole-FTL start
service restart_dnsmasq
/jffs/scripts/custom-configs.sh run
```

Access **Pi-hole**'s web UI at `asusrouter.com:5080` or `asusrouter.com:5443`.
