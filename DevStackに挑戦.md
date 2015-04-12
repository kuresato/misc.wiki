VirtualBoxにUbunutu14.04 Serverをインストールして、その上でDevStackに挑戦するメモ

# VirtualBoxで以下のようにネットワークを作る

* Host Only ネットワーク#1を作る 172.16.2.0/24
* Host Only ネットワーク#2を作る 172.16.3.0/24
* 仮想マシンの
 * NIC1にHost Only ネットワーク#1を割り当てる
 * NIC2にHost Only ネットワーク#2を割り当てる
 * NIC3にNATを割り当てる

# Ubuntuのネットワーク

    $ cat /etc/network/interfaces`
    # This file describes the network interfaces available on your system`
    # and how to activate them. For more information, see interfaces(5).`
    
    # The loopback network interface`
    auto lo`
    iface lo inet loopback`
    
    auto eth0`
    iface eth0 inet static`
      address 172.16.2.10`
      netmask 255.255.255.0`
    
    auto eth1`
    iface eth1 inet static`
      address 172.16.3.10`
      netmask 255.255.255.0`
    
    auto eth2`
    iface eth2 inet dhcp`

# DevStackを取得する

gitをインストール

    apt install git

devstack を取得

    git clone https://github.com/openstack-dev/devstack.git

Devstack入門を参考にlocal.confファイルを作成する。
https://github.com/rafiror/openstack/wiki/Devstack%E5%85%A5%E9%96%80


