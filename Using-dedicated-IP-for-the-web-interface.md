You can make **Pi-hole**'s webserver use a dedicated IP making `pi.hole` domain work without conflicting with your device's web server.

In the following instructions replace `192.168.1.254` with the IP address you wish to use.  
<ins>**Make sure it is within your LAN network range but outside your DHCP allocation range.**</ins>

> [!IMPORTANT]
> This following scripts are just an example!  
> You will have to do some research on your own if it doesn't work on your device.

> [!NOTE]
> On **ASUS** routers, you can use a different method instead of the script described in **step 1** below:
>
> - on **stock firmware** - you can use `extra-ip.sh` script from [jacklul/asuswrt-scripts](https://github.com/jacklul/asuswrt-scripts) repository
> - on **Asuswrt-Merlin** - you can create `/jffs/scripts/firewall-start` script:
>
> ```sh
> #!/bin/sh
> 
> ADDRESS=192.168.1.254/24
> INTERFACE=br0
> 
> if ! ip addr show dev "$INTERFACE" | grep -q "inet $ADDRESS "; then
>     ip -4 addr add "$ADDRESS" brd + dev "$INTERFACE" label "$INTERFACE:extra"
> fi
> ```

1. Create a new service script `/opt/etc/init.d/S05extra-ip`:  
    _Replace `br0` with the main interface that handles LAN connection on your device._

```sh
#!/bin/sh

ADDRESS=192.168.1.254/24
INTERFACE=br0
ENABLED=yes

case "$1" in
    start|restart)
        [ "$ENABLED" != "yes" ] && exit 0

        if ! ip addr show dev "$INTERFACE" | grep -q "inet $ADDRESS "; then
            ip -4 addr add "$ADDRESS" brd + dev "$INTERFACE" label "$INTERFACE:extra"
            echo "Added $ADDRESS to $INTERFACE"
        fi
    ;;
    stop|kill)
        if ip addr show dev "$INTERFACE" | grep -q "inet $ADDRESS "; then
            ip -4 addr delete "$ADDRESS" dev "$INTERFACE" label "$INTERFACE:extra"
            echo "Removed $ADDRESS from $INTERFACE"
        fi
    ;;
esac
```

2. Make it executable - `chmod +x /opt/etc/init.d/S05extra-ip`

3. Change the following in `/opt/etc/pihole/pihole.toml`:    
    _These settings can also be configured through the web interface under `Settings -> All Settings`, after toggling the switch from `Basic` to `Expert` in the top-right corner of the page._

```toml
[dns]
  [dns.specialDomains]
    [dns.reply.host]
      force4 = true
      IPv4 = "192.168.1.254"

[webserver]
  port = "192.168.1.254:80,192.168.1.254:443s"
```

4. **Pi-hole** should detect the changes in the config file and restart itself but in case it didn't run `/opt/etc/init.d/S65pihole-FTL restart`.

5. Access the web interface at [pi.hole](http://pi.hole/admin) or [192.168.1.254](http://192.168.1.254/admin).
