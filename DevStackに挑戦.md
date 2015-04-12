VirtualBoxにUbunutu14.04 Serverをインストールして、その上でDevStackに挑戦するメモ


`$ cat /etc/network/interfaces`
`# This file describes the network interfaces available on your system`
`# and how to activate them. For more information, see interfaces(5).`
`
`# The loopback network interface`
`auto lo`
`iface lo inet loopback`
`
`auto eth0`
`iface eth0 inet static`
  `address 172.16.2.10`
  `netmask 255.255.255.0`
`
`auto eth1`
`iface eth1 inet static`
  `address 172.16.3.10`
  `netmask 255.255.255.0`
`
`auto eth2`
`iface eth2 inet dhcp`
