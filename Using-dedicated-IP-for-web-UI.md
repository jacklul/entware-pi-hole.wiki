You can make **Pi-hole**'s webserver use dedicated IP on the `br0` interface making `pi.hole` domain work without conflicting with router's admin web UI.

Create new service in `/opt/etc/init.d/S05extra-ip`:

```shell
#!/bin/sh

ADDRESS=192.168.1.254/24
INTERFACE=br0
ENABLED=yes
PATH=/opt/sbin:/opt/bin:/opt/usr/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

case "$1" in
    start|restart)
        [ "$ENABLED" != "yes" ] && exit 0

        if ! ip addr show dev "$INTERFACE" | grep -q "inet $ADDRESS "; then
            ip addr add "$ADDRESS" dev "$INTERFACE"
            echo "Added $ADDRESS to $INTERFACE"
        fi
    ;;
    stop|kill)
        if ip addr show dev "$INTERFACE" | grep -q "inet $ADDRESS "; then
            ip addr delete "$ADDRESS" dev "$INTERFACE"
            echo "Removed $ADDRESS from $INTERFACE"
        fi
    ;;
esac
```
Replace `br0` with the main bridge interface that handles LAN in your device.  
On **Asuswrt-Merlin** you can probably run `ip addr add ...` command inside `/jffs/scripts/services-start` script instead of **Entware** service.

Update `/opt/etc/pihole/pihole.toml`:

```toml
[dns]
  [dns.specialDomains]
    [dns.reply.host]
      force4 = true
      IPv4 = "192.168.1.254"
      force6 = false
      IPv6 = ""

[webserver]
  port = "192.168.1.254:5080,192.168.1.254:5443s"
```

In both files replace `192.168.1.254` with the address you wish to use, it should be within range of your LAN network.

Restart **Pi-hole** service - `/opt/etc/init.d/S65pihole-FTL restart`.
Access the web UI at [pi.hole](http://pi.hole) or [192.168.1.254](http://192.168.1.254).
