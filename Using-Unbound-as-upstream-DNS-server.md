Install **Unbound** - `opkg install unbound-daemon`.

Optional but recommended for security:  
Add `unbound` user in **USB Application -> Servers Center -> Samba**.  
_On **Asuswrt-Merlin** you could also use `/jffs/configs/passwd.add` and `/jffs/configs/group.add` to do this._  
You will also need to change the owner of `/opt/var/lib/unbound` directory - `chown unbound:unbound /opt/var/lib/unbound`.

Rename `/opt/etc/unbound/unbound.conf` into `/opt/etc/unbound/unbound.conf.bak`, just in case.

Create new `/opt/etc/unbound/unbound.conf`:

```conf
server:
	#verbosity: 1
	#logfile: "/opt/var/log/unbound.log"
	use-syslog: yes

	pidfile: "/opt/var/run/unbound.pid"

	# chown -R unbound:unbound /opt/var/lib/unbound
	username: "unbound"
	directory: "/opt/var/lib/unbound"
	chroot: "/opt/var/lib/unbound"

	num-threads: 1

	interface: 127.0.0.1
	access-control: 127.0.0.1/32 allow

	port: 5335

	do-ip4: yes
	do-ip6: yes
	do-udp: yes
	do-tcp: yes

	prefer-ip6: no

	outgoing-port-permit: "10240-65335"

	cache-min-ttl: 60
	cache-max-ttl: 86400

	# To enable DNSSEC uncomment the following lines and run:
	#  install -m 644 /opt/etc/unbound/root.key /opt/var/lib/unbound/root.key
	#  chown unbound:unbound /opt/var/lib/unbound/root.key
	#module-config: "validator iterator"
	#auto-trust-anchor-file: "/opt/var/lib/unbound/root.key"

	# To use external root hints file uncomment the following line and run:
	#  wget https://www.internic.net/domain/named.cache -O /opt/var/lib/unbound/root.hints
	#  chmod 644 /opt/var/lib/unbound/root.hints
	#  chown unbound:unbound /opt/var/lib/unbound/root.hints
	#root-hints: "/opt/var/lib/unbound/root.hints"

	harden-short-bufsize: yes
	harden-large-queries: yes
	harden-glue: yes
	harden-dnssec-stripped: yes
	#harden-algo-downgrade: yes

	hide-identity: yes
	hide-version: yes
	identity: "DNS Server"

	qname-minimisation: yes
	deny-any: yes
	minimal-responses: yes

	#log-queries: yes
	#log-replies: yes
	#log-local-actions: yes
	#log-servfail: yes

	private-address: 192.168.0.0/16
	private-address: 169.254.0.0/16
	private-address: 172.16.0.0/12
	private-address: 10.0.0.0/8
	private-address: fd00::/8
	private-address: fe80::/10

	# Optimization for low memory systems
	outgoing-num-tcp: 1
	incoming-num-tcp: 1
	outgoing-range: 60
	msg-buffer-size: 8192
	msg-cache-size: 100k
	msg-cache-slabs: 1
	rrset-cache-size: 100k
	rrset-cache-slabs: 1
	infra-cache-numhosts: 200
	infra-cache-slabs: 1
	key-cache-size: 100k
	key-cache-slabs: 1
	neg-cache-size: 10k
	num-queries-per-thread: 30
	target-fetch-policy: "2 1 0 0 0 0"
```

If you decided to not create `unbound` user then you will have to comment the line containing `username: "unbound"`, otherwise the service won't start.

Start **Unbound** service - `/opt/etc/init.d/S61unbound start`.

Modify `/opt/etc/pihole/pihole.toml`:

```toml
[dns]
  upstreams = [
    "127.0.0.1#5335"
  ]
```

Restart **Pi-hole** service - `/opt/etc/init.d/S65pihole-FTL restart`.
