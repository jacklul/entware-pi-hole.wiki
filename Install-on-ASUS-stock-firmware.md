**This guide will configure the firmware’s DNS resolver to forward queries to Pi-hole.**  
**This method utilizes scripts from [jacklul/asuswrt-scripts](https://github.com/jacklul/asuswrt-scripts) repository.**  

1. Install main startup script: https://github.com/jacklul/asuswrt-scripts#installation   
**Read the warning carefully and apply [mentioned workaround](https://github.com/jacklul/asuswrt-scripts/tree/master/asusware-usbmount) when needed.**

2. Install required scripts:

```sh
# hotplug-event.sh and service-event.sh are optional but they improve reliability of the setup
curl -fsSL "https://raw.githubusercontent.com/jacklul/asuswrt-scripts/master/scripts/entware.sh" -o /jffs/scripts/entware.sh
curl -fsSL "https://raw.githubusercontent.com/jacklul/asuswrt-scripts/master/scripts/custom-configs.sh" -o /jffs/scripts/custom-configs.sh
curl -fsSL "https://raw.githubusercontent.com/jacklul/asuswrt-scripts/master/scripts/hotplug-event.sh" -o /jffs/scripts/hotplug-event.sh
curl -fsSL "https://raw.githubusercontent.com/jacklul/asuswrt-scripts/master/scripts/service-event.sh" -o /jffs/scripts/service-event.sh
chmod +x /jffs/scripts/*.sh
```

3. Plug your USB storage to your router if you didn't already.

4. Install **Entware**:

```sh
/jffs/scripts/entware.sh install /tmp/mnt/sda
# replace /tmp/mnt/sda with the actual path to your mounted storage!
```

5. Add `pihole` user in **USB Application -> Servers Center -> Samba**.

6. Install **Pi-hole** package: https://github.com/jacklul/entware-pi-hole/wiki#installation  
    _During the installation a random password will be generated for the web interface, you can change it with `pihole setpassword` command later._

7. Create `/jffs/scripts/dnsmasq.postconf`:

```bash
#!/bin/sh

[ -z "$1" ] && exit 1

# Make sure Pi-hole binary exists and the server is running on the expected port
# This IF condition is optional, you can get rid of it if you wish but
# until Pi-hole starts you might have no DNS resolution available
if [ -f /opt/bin/pihole-FTL ] && netstat -tulnp | grep -Fq "127.0.0.1:5053"; then
    # Ignore WAN DNS settings
    sed '/^resolv-file=/ s/^/#/' -i "$1"
    sed '/^servers-file=/ s/^/#/' -i "$1"
    sed '/^server=/ s/^/#/' -i "$1"

    # Forward queries to Pi-hole
    sed "/^user=/a server=127.0.0.1#5053" -i "$1"

    # Add IP and MAC address information to forwarded queries
    /opt/bin/pihole-FTL --config misc.dnsmasq_lines | grep -Fq "strip-subnet" && sed "/^server=/a add-subnet=32,128" -i "$1"
    /opt/bin/pihole-FTL --config misc.dnsmasq_lines | grep -Fq "strip-mac" && sed "/^server=/a add-mac=text" -i "$1"

    # Let Pi-hole handle caching
    sed '/^cache-size/ s/^/#/' -i "$1"
    sed "/^user=/a cache-size=0" -i "$1"

    # Let Pi-hole handle DNSSEC
    if grep -q "^dnssec" "$1"; then
        sed '/^dnssec/ s/^/#/' -i "$1"
        sed '/^trust-anchor/ s/^/#/' -i "$1"
        sed '/^proxy-dnssec/ s/^/#/' -i "$1"
    fi

    # Pi-hole won't work with this option
    if grep -q "^stop-dns-rebind" "$1"; then
        sed '/^stop-dns-rebind/ s/^/#/' -i "$1"
    fi

    # Any DNS entry including LAN domain name will not be forwarded to Pi-hole when
    # 'Forward local domain queries' is disabled in the router settings.
    # Parse Pi-hole config and put those domains into Dnsmasq config directly instead...
    if grep -q "^local=" "$1"; then
        local_domain="$(grep '^domain=' "$1" | cut -d'=' -f2)"

        if [ -n "$local_domain" ]; then
            cat << EOF >> "$1"

# Pi-hole Local DNS ('$local_domain' domain only)
EOF

            /opt/bin/pihole-FTL --config dns.hosts | tr -d '[]' | tr ',' '\n' | \
                sed -E 's/ *([0-9.]+) ([a-z0-9.-]+)/address=\/\2\/\1/' | \
                    grep -F ".$local_domain/" >> "$1"
        fi
    fi

    # Warn if DNS loop configuration is detected
    if ! grep -q "^local=" "$1" && /opt/bin/pihole-FTL --config dns.revServers | grep -Fq "127.0.0.1#53"; then
        logger -t "$(basename "$0")" "Warning: DNS loop configuration detected - 'Forward local domain queries' is enabled in the router settings while Pi-hole uses the router for reverse lookups!"
    fi

    # Make sure system uses Pi-hole for DNS requests
    # This is optional, you can skip it if you don't want
    # software installed on the router to query Pi-hole
    resolvconf="$(readlink -f /etc/resolv.conf)"
    if ! head -n 1 "$resolvconf" | grep -q "^nameserver 127.0.0.1"; then
        sed '/127.0.0.1/d' -i "$resolvconf"
        sed '1i nameserver 127.0.0.1' -i "$resolvconf"
    fi
fi
```

8. Make it executable - `chmod +x /jffs/scripts/dnsmasq.postconf`

9. Create `/opt/etc/init.d/S99restart-dnsmasq`:  
    _If you decided to remove the IF condition in `dnsmasq.postconf` then you don't need this service script and can skip this step._

```sh
#!/bin/sh
# Restart Dnsmasq so that the changes from dnsmasq.postconf can apply

case "$1" in
    start)
        {
            sleep 15
            service restart_dnsmasq
        } > /dev/null 2>&1 &
    ;;
    restart)
        service restart_dnsmasq
    ;;
esac
```

10. Make it executable - `chmod +x /opt/etc/init.d/S99restart-dnsmasq`

11. Edit `/opt/etc/pihole/pihole.toml` and modify:  
    _Change `192.168.1.0/24` to match your LAN network and `lan` to match your LAN domain name._

```toml
[dns]
  upstreams = [ 
    "1.1.1.1",  # As an example we are using Cloudflare DNS servers here
    "1.0.0.1"   # This can also be set in the web interface -> Settings -> DNS
  ]
  port = 5053
  interface = "lo"
  listeningMode = "BIND"
  revServers = [
    "true,192.168.1.0/24,127.0.0.1#53,lan"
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

[misc]
  dnsmasq_lines = [
    "strip-subnet",
    "strip-mac"
  ]
```

12. In your router's web GUI go to **LAN -> DHCP Server** and make sure `Advertise router's IP in addition to user-specified DNS` is turned on and no other DNS server is set in that section (DNS set on the **WAN** page should be external).  
    You should also disable `Forward local domain queries to upstream DNS` in **WAN -> Internet Connection** as it can create a DNS loop with `dns.revServers` set.

13. Start everything up:

```sh
/jffs/scripts/hotplug-event.sh start
/jffs/scripts/service-event.sh start
/jffs/scripts/custom-configs.sh start
/opt/etc/init.d/S65pihole-FTL start
# wait for like 10 seconds to let the pihole-FTL fully start
service restart_dnsmasq
/jffs/scripts/custom-configs.sh run
```

14. Access **Pi-hole**'s web interface at [asusrouter.com:5080](http://asusrouter.com:5080/admin) or [asusrouter.com:5443](https://asusrouter.com:5443/admin)  and [proceed to configuration](https://github.com/jacklul/entware-pi-hole/wiki#configuration).
