You can make **Pi-hole**'s webserver use a dedicated IP making `pi.hole` domain work without conflicting with device's web UI.

> [!NOTE]
> This following scripts are just an example!  
> You will have to do some research on your own if it doesn't work on your device.

In the following instructions replace `192.168.1.254` with the IP address you wish to use.  
<ins>**Make sure it is within your LAN network range but outside your DHCP allocation range.**</ins>

Create a new service script in `/opt/etc/init.d/S05extra-ip`:

```shell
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
Replace `br0` with the main interface that handles LAN connection on your device.

On **Asus** routers you can replace the service script above with:
- on **stock firmware** - you can use `extra-ip.sh` script from [jacklul/asuswrt-scripts](https://github.com/jacklul/asuswrt-scripts) repository
- on **Asuswrt-Merlin** - you can use `/jffs/scripts/services-start` script to run `ip addr add ...` command from the above script, sample script:
  ```shell
  #!/bin/sh
  
  ADDRESS=192.168.1.254/24
  INTERFACE=br0
  
  if ! ip addr show dev "$INTERFACE" | grep -q "inet $ADDRESS "; then
      ip -4 addr add "$ADDRESS" brd + dev "$INTERFACE" label "$INTERFACE:extra"
  fi
  ```
  You might also need to watch for network related events in `/jffs/scripts/service-event-end` script and re-run the code above as those can reconfigure the interface.

Update `/opt/etc/pihole/pihole.toml`:

```toml
[dns]
  [dns.specialDomains]
    [dns.reply.host]
      force4 = true
      IPv4 = "192.168.1.254"

[webserver]
  port = "127.0.0.1:5080,192.168.1.254:80,192.168.1.254:443s"
  # 127.0.0.1:5080 is required by some operations in 'pihole' command (API)
```

**Pi-hole** should detect the changes in the config file and restart itself but in case it didn't run `/opt/etc/init.d/S65pihole-FTL restart`. 
 
Access the web UI at [pi.hole](http://pi.hole) or [192.168.1.254](http://192.168.1.254).
