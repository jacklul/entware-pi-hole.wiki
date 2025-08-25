## These instructions are based on experience by @bibikalka1 to install and configure the PiHole on AC86U router:

The goal here is to run an on-router instance of PiHole, keep it as a separate virtual IP address, and enable quick switching back to either an external PiHole or built-in router DNS. The built-in router DNS will continue running, but will not be used.

0) Check your "DNS Director" tab on Asus web interface, capture your current settings as screenshots. Set "Global Redirection" to "Router", hit "Apply".

1) Assuming you are running Entware on Asus Merlin, open AMTM from command line, and uninstall Diversion from menu (d, 6 from within Diversion). Backup config first if you'd like (d, 8) before uninstalling for possible future use. Here we are reverting back to stock DNS server.

2) Follow instructions on how to install Entware version of PiHole after setting up the correct repository. Stop after the download [opkg update && opkg install pi-hole], don't start anything yet. After you install it you should have this file: /opt/etc/init.d/S65pihole-FTL






