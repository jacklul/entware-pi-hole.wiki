**This guide will configure the firmware’s DNS resolver to forward queries to Pi-hole.**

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

**Optional but recommended:** Add `pihole` user in **USB Application -> Servers Center -> Samba**.

Install **Pi-hole** package: https://github.com/jacklul/entware-pi-hole#installation

_During the installation a random password will be generated for the web UI, you can change it with `pihole setpassword` command later._

Create `/jffs/scripts/dnsmasq.postconf`:

```bash
#!/bin/sh

[ -z "$1" ] && exit 1

PATH=/opt/sbin:/opt/bin:$PATH
resolvconf="$(readlink -f /etc/resolv.conf)"
syslog_tag="$(basename "$0")"

# Make sure Pi-hole exists and is running on the expected port
# This IF condition is optional, you can get rid of it if you wish but
# until Pi-hole starts you might have no DNS resolution available
if [ -f /opt/bin/pihole-FTL ] && netstat -tulnp | grep -Fq "127.0.0.1:5053"; then
    # Ignore firmware defined servers
    sed '/^resolv-file=/ s/^/#/' -i "$1"
    sed '/^servers-file=/ s/^/#/' -i "$1"
    sed '/^server=/ s/^/#/' -i "$1"

    # Define server to forward queries to
    sed "/^user=/a server=127.0.0.1#5053" -i "$1"

    # Forward origin IP and MAC address
    pihole-FTL --config misc.dnsmasq_lines | grep -Fq "strip-subnet" && sed "/^server=/a add-subnet=32,128" -i "$1"
    pihole-FTL --config misc.dnsmasq_lines | grep -Fq "strip-mac" && sed "/^server=/a add-mac=text" -i "$1"

    # Let Pi-hole handle caching
    sed '/^cache-size=/ s/^/#/' -i "$1"

    # Pi-hole should handle DNSSEC
    if grep -q "^dnssec" "$1"; then
        logger -t "$syslog_tag" "Warning: Disabling DNSSEC support since Pi-hole should handle it instead!"

        sed '/^dnssec/ s/^/#/' -i "$1"
        sed '/^trust-anchor/ s/^/#/' -i "$1"
        sed '/^proxy-dnssec/ s/^/#/' -i "$1"
    fi

    # Pi-hole won't work with this option
    if grep -q "^stop-dns-rebind" "$1"; then
        logger -t "$syslog_tag" "Warning: Disabling DNS Rebind protection to prevent interference with Pi-hole!"

        sed '/^stop-dns-rebind/ s/^/#/' -i "$1"
    fi

    # Any DNS entry including LAN domain name will not be forwarded to Pi-hole when
    # 'Forward local domain queries' is disabled in the router settings.
    # Parse Pi-hole config and put those domains into Dnsmasq config directly instead...
    if grep -q "^local=" "$1"; then
        local_domain="$(grep '^domain=' "$1" | cut -d'=' -f2)"

        if [ -n "$local_domain" ]; then
            logger -t "$syslog_tag" "Adding Pi-hole Local DNS entries for domain '$local_domain'..."

            cat << EOF >> "$1"

# Pi-hole Local DNS ('$local_domain' domain only)
EOF

            pihole-FTL --config dns.hosts | tr -d '[]' | tr ',' '\n' | \
                sed -E 's/ *([0-9.]+) ([a-z0-9.-]+)/address=\/\2\/\1/' | \
                    grep -F ".$local_domain/" >> "$1" 
        fi
    fi

    # Warn if DNS loop configuration is detected
    if ! grep -q "^local=" "$1" && pihole-FTL --config dns.revServers | grep -Fq "127.0.0.1#53"; then
        logger -t "$syslog_tag" "Warning: DNS loop configuration detected - 'Forward local domain queries' is enabled in the router settings while Pi-hole uses the router for reverse lookups!"
    fi

    # Make sure system uses Pi-hole for DNS requests
    if ! head -n 1 "$resolvconf" | grep -q "^nameserver 127.0.0.1"; then
        logger -t "$syslog_tag" "Modifying '$resolvconf' to prioritize Pi-hole..."

        sed '/127.0.0.1/d' -i "$resolvconf"
        sed '1i nameserver 127.0.0.1' -i "$resolvconf"
    fi
fi
```

Make it executable - `chmod +x /jffs/scripts/dnsmasq.postconf`.

Create `/opt/etc/init.d/S95restart-dnsmasq`:
```shell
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

Make it executable - `chmod +x /opt/etc/init.d/S95restart-dnsmasq`.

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
You should also disable `Forward local domain queries to upstream DNS` in **WAN -> Internet Connection**.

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
