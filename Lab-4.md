Useful Commands to know: 
* ssh domain@ip.of.domain
* firewall-cmd --list-all
* firewall-cmd --reload
* firewall-cmd --add-service=dhcp --permanent
* systemctl enable dhcpd
* systemctl status dhcp

This lab had me install and configure a DHCP service onto my dhcp01 system.

A DHCP is a network server that automatically provides and assigns IP addresses, default gateways and other network parameters to client devices.
DHCP helps with network setup as without DHCP, IP addresses for new computers or computers that are moved from one subnet to another must be configured manually