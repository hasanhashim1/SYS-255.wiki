First I installed a DHCP to Linux: using "yum install dhcp"
Then you need to do some configuration in the dhcpd.conf file. I used vi to edit it.
Then I started my DHCP serves: "systemctl start dhcpd"
and if I need to stop  the service I would use: "systemctl enable dhcpd"
Also, don't forget to Configure the Firewall.