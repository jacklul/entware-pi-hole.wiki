## These instructions are based on experience by @bibikalka1 on how to install and configure the PiHole on Asus Merlin router specifically:

The goal here is to run an on-router instance of PiHole, keep it as a separate virtual IP address, and enable quick switching back to either an external PiHole or built-in router DNS. The built-in router DNS will continue running, but will not be used.

0) Check your "DNS Director" tab on Asus web interface, capture your current settings as screenshots. Set "Global Redirection" to "Router", hit "Apply".

1) Assuming you are running Entware on Asus Merlin, open AMTM from command line, and uninstall Diversion from menu (d, 6 from within Diversion) if it is currently running. Backup config first if you'd like (d, 8) before uninstalling for possible future use. Here we are reverting back to stock Merlin DNS server.

2) Follow instructions on how to install Entware version of PiHole after setting up the correct repository. Stop after the download [opkg update && opkg install pi-hole], don't start anything yet. After you install it you should have this file: /opt/etc/init.d/S65pihole-FTL

3) Open AMTM again, install "unbound Manager". Hit "1" (update), hit "3" (start). Now you should have unbound running on 127.0.0.1:53535

4) In the following, we'll assume your virtual IP for this PiHole instance is 192.168.1.20, ensure this value is outside of the DHCP range in LAN/DHCP Server page. With this IP we'll set up a new virtual IP, and make the PiHole service listen on 192.168.1.20:53

5) Create a script named '/opt/etc/init.d/S64extra-ip' , with these contents while replacing 192.168.1.20 in ADDRESS with the one you want to use for PiHole:

```bash
#!/bin/sh

ADDRESS=192.168.1.20/24
INTERFACE=br0
ENABLED=yes
LABEL=br0:pihole

case "$1" in
    start|restart)
        [ "$ENABLED" != "yes" ] && exit 0
        if ! ip addr show dev "$INTERFACE" | grep -q "inet $ADDRESS "; then
            ip -4 addr add "$ADDRESS" brd + dev "$INTERFACE" label "$LABEL"
            echo "Added $ADDRESS to $INTERFACE"
        fi
    ;;
    stop|kill)
        if ip addr show dev "$INTERFACE" | grep -q "inet $ADDRESS "; then
            ip -4 addr delete "$ADDRESS" brd + dev "$INTERFACE" label "$LABEL"
            echo "Removed $ADDRESS from $INTERFACE"
        fi
    ;;
esac
```
Change script permissions : 
```bash
chmod 755 /opt/etc/init.d/S64extra-ip
```

6) All the required updates are going into '/opt/etc/pihole/pihole.toml' config file. Please see my default config, and my working config pihole.toml files. You can diff these 2, as well as your default config and my default config. Probably easiest to copy my working config as is, and replace the password via 'pihole setpassword'. You will need to replace every occurence of 192.168.1.20 with your designated PiHole address.

7) Change PiHole web server password, and try to start it manually:
```bash
pihole setpassword
/opt/etc/init.d/S64extra-ip start
/opt/etc/init.d/S65pihole-FTL start
```

8) Open 'http://192.168.1.20/admin/login'. See if it has any warnings. Examine any log messages in /opt/var/log/messages. Also check out log files in /opt/var/log/messages/pihole.

9) If it looks as if PiHole is running properly, go to "DNS Director" tab on Asus web interface. Enable it (set to ON). Set "Global Redirection" to "User defined 1", set "User defined DNS 1" to 192.168.1.20, hit "Apply". Try to go to a webpage on any connected device, and check that you are registering DNS hits in PiHole web interface ('http://192.168.1.20/admin/login').

**Notes:**

To bypass PiHole for all devices, set "Global Redirection" back to "Router".

If not using unbound, reconfigure pihole.toml back to the stock DNS server:
```bash
  upstreams = [
    "127.0.0.1#53"
  ] ### CHANGED, default = []
```

If using an external PiHole instance (not on the router), change "DNS Director" "Global Redirection" to "User defined 1", set "User defined DNS 1" to the IP of this external PiHole server. Add external PiHole ethernet address to the table below, and set to "No Redirection". Hit "Apply".

