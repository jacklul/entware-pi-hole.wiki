## These instructions are based on experience by @bibikalka1 on how to install and configure the PiHole on Asus Merlin router specifically around August 2025:

_The goal here is to run an on-router instance of PiHole, keep it as a separate virtual IP address, and enable quick switching back to either an external PiHole or built-in router DNS. The built-in router DNS will continue running, but will not be used._

**0)** 
Check your "**DNS Director**" tab on Asus web interface, capture your current settings as screenshots. Set "**Global Redirection**" to "**Router**", hit "**Apply**".

**1)** 
Assuming you are running Entware on Asus Merlin, open AMTM from command line, and uninstall Diversion from menu (d, 6 from within Diversion) if it is currently running. Backup config first if you'd like (d, 8) before uninstalling for possible future use. Here we are reverting back to stock Merlin DNS server.

**2)** 
Follow instructions on how to install Entware version of PiHole after setting up the correct repository:
https://github.com/jacklul/entware-pi-hole/wiki#installation

Stop after the install step [_opkg update && opkg install pi-hole_], don't start anything yet. After you install it you should have this file: /opt/etc/init.d/S65pihole-FTL

**3)** 
Open AMTM again, install "**unbound Manager**". Hit "1" (update), hit "3" (start). Now you should have unbound running on 127.0.0.1:53535

**4)** 
In the following, we'll assume your virtual IP for this PiHole instance is 192.168.1.20, ensure this value is outside of the DHCP range in LAN/DHCP Server page. With this IP we'll set up a new virtual IP, and make the PiHole service listen on 192.168.1.20:53

**5)** 
Create a script named '/opt/etc/init.d/S64extra-ip' , with these contents while replacing 192.168.1.20 in ADDRESS with the one you want to use for PiHole - script is also available [here](https://raw.githubusercontent.com/bibikalka1/Asus_Merlin_misc/refs/heads/main/pi-hole/S64extra-ip)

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

**6)** 
All the required updates are going into '/opt/etc/pihole/pihole.toml' config file. Please see my original config created automatically during Pi-Hole install - [pihole_orig.toml](https://raw.githubusercontent.com/bibikalka1/Asus_Merlin_misc/refs/heads/main/pi-hole/pihole_orig.toml), and my final customized config for a separate Pi-Hole instance [pihole_separate.toml](https://raw.githubusercontent.com/bibikalka1/Asus_Merlin_misc/refs/heads/main/pi-hole/pihole_separate.toml). You can download and diff these 2, as well as your original config and my original config [pihole_orig.toml]. Probably easiest to copy my working config as is, and replace the password via 'pihole setpassword'. You will need to replace every occurence of 192.168.1.20 with your designated PiHole address.

**7)** 
Change PiHole web server password, and try to start PiHole manually:
```bash
pihole setpassword
/opt/etc/init.d/S64extra-ip start
/opt/etc/init.d/S65pihole-FTL start
```

**8)** 
Open PiHole admin interface at 'http://192.168.1.20/admin/login'. See if it has any warnings. Examine any log messages in /opt/var/log/messages. Also check out log files in /opt/var/log/messages/pihole.

**9)** 
If it looks as if PiHole is running properly, go to "**DNS Director**" tab on Asus web interface. Enable it (set to ON). Set "**Global Redirection**" to "**User defined 1**", set "**User defined DNS 1**" to 192.168.1.20, hit "**Apply**". Try to go to a webpage on any connected device, and check that you are registering DNS hits in PiHole web interface ('http://192.168.1.20/admin/login'). If you choose, examine the pihole test info after running 'pihole -d' command and ensure that things make sense. If everything is good - you are done. Upon next reboot PiHole will start automatically.

**Notes:**

To bypass PiHole for all devices, set "**Global Redirection**" back to "**Router**".

If not using unbound, reconfigure pihole.toml back to the stock DNS server:
```bash
  upstreams = [
    "127.0.0.1#53"
  ] ### CHANGED, default = []
```

If using an external PiHole instance (not on the router), change "**DNS Director**" "**Global Redirection**" to "**User defined 1**", set "**User defined DNS 1**" to the IP of this external PiHole server. Add external PiHole ethernet address to the "**Client List**", and set to "**No Redirection**". Hit "**Apply**".

**Differences (diff -c) between blank and final customized pihole.toml that are posted as separate Wiki pages:**
```bash
*** pihole_orig.toml	2025-08-11 16:21:40.000000000 -0500
--- pihole_separate.toml	2025-08-25 16:06:49.719632891 -0500
***************

*** 9,15 ****
    #
    # Possible values are:
    #     array of IP addresses and/or hostnames, optionally with a port (#...)
!   upstreams = []
  
    # Use this option to control deep CNAME inspection. Disabling it might be beneficial
    # for very low-end devices
--- 9,17 ----
    #
    # Possible values are:
    #     array of IP addresses and/or hostnames, optionally with a port (#...)
!   upstreams = [
!     "127.0.0.1#53535"
!   ] ### CHANGED, default = []
  
    # Use this option to control deep CNAME inspection. Disabling it might be beneficial
    # for very low-end devices
***************
*** 145,151 ****
    #
    # Possible values are:
    #     a valid interface name
!   interface = "eth0"
  
    # Add A, AAAA and PTR records to the DNS. This adds one or more names to the DNS with
    # associated IPv4 (A) and IPv6 (AAAA) records
--- 147,153 ----
    #
    # Possible values are:
    #     a valid interface name
!   interface = "br0:pihole" ### CHANGED, default = "eth0"
  
    # Add A, AAAA and PTR records to the DNS. This adds one or more names to the DNS with
    # associated IPv4 (A) and IPv6 (AAAA) records
***************
*** 187,193 ****
    #       configuration file. This is useful if you want to manually configure the
    #       listening mode in auxiliary configuration files. This option is really meant
    #       for advanced users only, support for this option may be limited.
!   listeningMode = "LOCAL"
  
    # Log DNS queries and replies to pihole.log
    queryLogging = true
--- 189,195 ----
    #       configuration file. This is useful if you want to manually configure the
    #       listening mode in auxiliary configuration files. This option is really meant
    #       for advanced users only, support for this option may be limited.
!   listeningMode = "BIND" ### CHANGED, default = "LOCAL"
  
    # Log DNS queries and replies to pihole.log
    queryLogging = true
***************
*** 324,336 ****
        # be used to use a fixed, rather than the dynamically obtained, address when Pi-hole
        # responds to the following names: [ "pi.hole", "<the device's hostname>",
        # "pi.hole.<local domain>", "<the device's hostname>.<local domain>" ]
!       force4 = false
  
        # Custom IPv4 address for the Pi-hole host
        #
        # Possible values are:
        #     <valid IPv4 address> or empty string ("")
!       IPv4 = ""
  
        # Use a specific IPv6 address for the Pi-hole host? See description for the IPv4
        # variant above for further details.
--- 326,338 ----
        # be used to use a fixed, rather than the dynamically obtained, address when Pi-hole
        # responds to the following names: [ "pi.hole", "<the device's hostname>",
        # "pi.hole.<local domain>", "<the device's hostname>.<local domain>" ]
!       force4 = true ### CHANGED, default = false
  
        # Custom IPv4 address for the Pi-hole host
        #
        # Possible values are:
        #     <valid IPv4 address> or empty string ("")
!       IPv4 = "192.168.1.20" ### CHANGED, default = ""
  
        # Use a specific IPv6 address for the Pi-hole host? See description for the IPv4
        # variant above for further details.
***************
*** 483,489 ****
  
    [ntp.ipv4]
      # Should FTL act as network time protocol (NTP) server (IPv4)?
!     active = true
  
      # IPv4 address to listen on for NTP requests
      #
--- 485,491 ----
  
    [ntp.ipv4]
      # Should FTL act as network time protocol (NTP) server (IPv4)?
!     active = false ### CHANGED, default = true
  
      # IPv4 address to listen on for NTP requests
      #
***************
*** 493,499 ****
  
    [ntp.ipv6]
      # Should FTL act as network time protocol (NTP) server (IPv6)?
!     active = true
  
      # IPv6 address to listen on for NTP requests
      #
--- 495,501 ----
  
    [ntp.ipv6]
      # Should FTL act as network time protocol (NTP) server (IPv6)?
!     active = false ### CHANGED, default = true
  
      # IPv6 address to listen on for NTP requests
      #
***************
*** 503,509 ****
  
    [ntp.sync]
      # Should FTL try to synchronize the system time with an upstream NTP server?
!     active = true
  
      # NTP upstream server to sync with, e.g., "pool.ntp.org". Note that the NTP server
      # should be located as close as possible to you in order to minimize the time offset
--- 505,511 ----
  
    [ntp.sync]
      # Should FTL try to synchronize the system time with an upstream NTP server?
!     active = false ### CHANGED, default = true
  
      # NTP upstream server to sync with, e.g., "pool.ntp.org". Note that the NTP server
      # should be located as close as possible to you in order to minimize the time offset
***************
*** 660,666 ****
    #
    # Possible values are:
    #     comma-separated list of <[ip_address:]port>
!   port = "80o,443os,[::]:80o,[::]:443os"
  
    # Maximum number of worker threads allowed.
    # The Pi-hole web server handles each incoming connection in a separate thread.
--- 662,668 ----
    #
    # Possible values are:
    #     comma-separated list of <[ip_address:]port>
!   port = "127.0.0.1:5080,192.168.1.20:80,192.168.1.20:5443s" ### CHANGED, default = "80o,443os,[::]:80o,[::]:443os"
  
    # Maximum number of worker threads allowed.
    # The Pi-hole web server handles each incoming connection in a separate thread.
***************
*** 671,677 ****
    # threads are only created when needed due to incoming connections.
    # The value 0 means the number of threads is 50 (as per default settings of CivetWeb)
    # for backwards-compatible behavior.
!   threads = 50
  
    # Additional HTTP headers added to the web server responses.
    # The headers are added to all responses, including those for the API.
--- 673,679 ----
    # threads are only created when needed due to incoming connections.
    # The value 0 means the number of threads is 50 (as per default settings of CivetWeb)
    # for backwards-compatible behavior.
!   threads = 4 ### CHANGED, default = 50
  
    # Additional HTTP headers added to the web server responses.
    # The headers are added to all responses, including those for the API.
***************

*** 1025,1031 ****
    #
    # Possible values are:
    #     array of valid dnsmasq config line options
!   dnsmasq_lines = []
  
    # Log additional information about queries and replies to pihole.log
    # When this setting is enabled, the log has extra information at the start of each
--- 1027,1035 ----
    #
    # Possible values are:
    #     array of valid dnsmasq config line options
!   dnsmasq_lines = [
!     "except-interface=lo"
!   ] ### CHANGED, default = []
  
    # Log additional information about queries and replies to pihole.log
    # When this setting is enabled, the log has extra information at the start of each
***************
```