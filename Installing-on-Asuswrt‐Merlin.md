Entware install instructions: https://github.com/Entware/Entware/wiki/Install-on-Asuswrt-Merlin-firmware

Install Pi-hole package: https://github.com/jacklul/entware-pi-hole#installation

Enable custom scripts by turning on `Enable JFFS custom scripts and configs` in **Administration -> System**.

Create `/jffs/scripts/dnsmasq.postconf`:

```sh
#!/bin/sh

! grep -q "port=8053" "$1" && sed "/interface=/{n;s/^/port=8053\n/}" -i "$1"
```

Edit `/opt/etc/pihole/pihole.toml` and modify:

```toml
[dns]
  port = 53
  interface = ""
  listeningMode = "LOCAL"
  revServers = [
    "true,192.168.1.0/24,127.0.0.1#8053,lan"
  ]

[webserver]
  port = "5080,[::]:5080,5443s,[::]:5443s"
```

Change `192.168.1.0/24` to match your LAN network.

(optional) Add 'pihole' user in `USB Application -> Servers Center -> Samba`, you will also need to install `sudo` package with **opkg**.  
You could also use `/jffs/configs/passwd.add` and `/jffs/configs/group.add` to do this.

Set the router to be the only DNS server in `WAN -> DHCP Server`.

Restart services:

```sh
service restart_dnsmasq
/opt/etc/init.d/S55pihole-FTL restart
```

Access Pi-hole's web UI at `asusrouter.com:5080` or `asusrouter.com:5443`.
