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

Optional but recommended for security:  
Add `pihole` user in **USB Application -> Servers Center -> Samba**.

Install **Pi-hole** package: https://github.com/jacklul/entware-pi-hole#installation

_During the installation a random password will be generated for the web UI, you can change it with `pihole setpassword` command later._

Create `/jffs/scripts/dnsmasq.postconf`:

```bash
#!/usr/bin/env bash
# This script requires bash due to usage of sed with '\n' character

# Ignore firmware defined servers
sed -e '/^resolv-file=/ s/^/#/' -i "$1"
sed -e '/^servers-file=/ s/^/#/' -i "$1"
sed -e '/^server=/ s/^/#/' -i "$1"

# Pi-hole's Local DNS feature won't work with this option
sed -e '/^stop-dns-rebind/ s/^/#/' -i "$1"

# Let Pi-hole handle DNSSEC if needed
sed -e '/^dnssec/ s/^/#/' -i "$1"
sed -e '/^trust-anchor/ s/^/#/' -i "$1"
sed -e '/^proxy-dnssec/ s/^/#/' -i "$1"

# Let Pi-hole handle caching
sed -e '/^cache-size=/ s/^/#/' -i "$1"

# Define server to forward queries to
sed "/^user=/{n;s/^/server=127.0.0.1#5053\n/}" -i "$1"

# Prevent the router from forwarding local lookups further
! grep -q "^bogus-priv" "$1" && sed "/^server=/{n;s/^/bogus-priv\n/}" -i "$1"
! grep -q "^domain-needed" "$1" && sed "/^server=/{n;s/^/domain-needed\n/}" -i "$1"

# Forward origin IP and MAC address
grep -q "\"strip-subnet\"" /opt/etc/pihole/pihole.toml && sed "/^server=/{n;s/^/add-subnet=32,128\n/}" -i "$1"
grep -q "\"strip-mac\"" /opt/etc/pihole/pihole.toml && sed "/^server=/{n;s/^/add-mac=text\n/}" -i "$1"

# Make sure system uses Pi-hole for DNS requests
if ! head -n 1 /tmp/resolv.conf | grep -q "^nameserver 127.0.0.1"; then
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
