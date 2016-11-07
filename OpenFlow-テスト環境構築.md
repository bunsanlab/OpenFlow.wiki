## OpenFlowテスト環境 構築手順(ESXi)
#####16.04だとうまく動かなかった

###1. Ubuntu14.04 3台構築(Server版)
####1-1 Ubuntu14.04-Serverのインストール
  vm1:OFS1 (OpenFlow Switch)
  vm2:Cli1 (クライアント)
  vm3:Cli2 (クライアント)

###2. LANセグメント作成
VMNICを結線するためのLANセグメントを作成する。(ESXi上で仮想Switchを必要数作成)
####2-1 Create the LAN Segment
- ofs1_eth1-cli1-eth0
- ofs1_eth2-cli2-eth0

###3. UbuntuServer構築
  1. Ubuntu14.04構築(Server版)のVMを複製し、「ofs」「cli1」「cli2」VMを作成。
####2-1 ofs-NICの追加(ESXi)
- NIC1 LANSeg (VLAN1:対外接続用)
- NIC2 LANSeg (ofs1_eth1-cli1-eth0)
- NIC3 LANSeg (ofs1_eth2-cli2-eth0)

####2-2 cli1-NICの追加(ESXi)
- NIC1 LANSeg (ofs1_eth1-cli1-eth0)

####2-3 cli2-NICの追加(ESXi)
- NIC1 LANSeg (ofs1_eth2-cli2-eth0)

###2-4 IPaddressの変更
VM:ofs
vi /etc/network/interfaces
```
auto eth0
iface eth0 inet static
address 192.168.0.200
netmask 255.255.255.0
gateway 192.168.0.1
dns-nameservers 192.168.0.1

iface ofbr1 inet static
address 10.0.0.100
netmask 255.0.0.0
broadcast 10.255.255.255

auto eth1
iface eth1 inet manual
up ifconfig $IFACE 0.0.0.0 promisc up
post-down ifconfig $IFACE down

auto eth2
iface eth2 inet manual
up ifconfig $IFACE 0.0.0.0 promisc up
post-down ifconfig $IFACE down
```
VM:cli1
vi /etc/network/interfaces
```
auto eth0
iface eth0 inet static
address 192.168.0.200
netmask 255.255.255.0
gateway 192.168.0.1
dns-nameservers 192.168.0.1
```
VM:cli2
vi /etc/network/interfaces
```
auto eth0
iface eth0 inet static
address 192.168.0.200
netmask 255.255.255.0
gateway 192.168.0.1
dns-nameservers 192.168.0.1
```
reboot
ifconfig で設定内容を確認

###3. OpenvSwitchのインストール
####3-1 openvswitchのインストール
- apt-get -y update
- apt-get -y install openvswitch-switch




