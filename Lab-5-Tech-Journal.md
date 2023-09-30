I think that defining what each system does is going to help me understand what to do with them, so for starters:

# fw01
* router and firewall configuration

# ad01
* Active Domain controller

# dhcp01
* dhcp server setup

# wks01
* windows workstation

I think the smartest thing to start with would be fw01 as it houses the firewall and allows me to interface the IP Address. 

The next step that I think would be smart is to configure the host and network on ad01 via the server manager

Next would be to configure DHCP services with these network settings:
IP ADDR: 10.0.5.3
Gateway: 10.0.5.2
DNS: 10.0.5.5
Search Domain: harrison.local
Hostname: dhcp01-harrison

The final step would to create users, and policies to have a secure environment.





