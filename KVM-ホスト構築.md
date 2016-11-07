## OpenFlowテスト環境 構築手順(ESXi)


###1. Ubuntu14.04 3台構築(Server版)
####1-1 Ubuntu14.04-Serverのインストール
  vm1:OFS1
  vm2:Cli1
  vm3:Cli2

###2. LANセグメント作成
VMNICを結線するためのLANセグメントを作成する。(ESXi上で仮想Switchを必要数作成)
####2-1 Create the LAN Segment
- ofs1_eth1-cli1-eth0
- ofs1_eth2-cli2-eth0

###3. UbuntuServer構築
  1. Ubuntu14.04構築(Server版)のVMを複製し、「ofs」「cli1」「cli2」VMを作成。
####2-1 ofs-NICの追加(ESXi)
- NIC1 NAT (Default)
- NIC2 LANSeg (ofs1_eth1-cli1-eth0)
- NIC3 LANSeg (ofs1_eth2-cli2-eth0)

####2-2 cli1-NICの追加(ESXi)
- NIC1 LANSeg (ofs1_eth1-cli1-eth0)

####2-3 cli2-NICの追加(ESXi)
- NIC1 LANSeg (ofs1_eth2-cli2-eth0)

####2-2 hostnameの変更
vi /etc/hostname
```
kvm
```
vi /etc/hosts
```
127.0.0.1   localhost
ipaddress   kvm
```
###2-3 IPaddressの変更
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
reboot
ifconfig で設定内容を確認

####2-4 必要パッケージインストール
apt -y install qemu-kvm
apt -y install libvirt0 libvirt-bin python-libvirt virt-manager
reboot
KVMが機能するか確認
$kvm-ok
```
INFO: /dev/kvm exists
KVM acceleration can be used
```

###3. The Create a VM on KVM ubuntu
####3-1 ISOを用意
wget http://releases.ubuntu.com/14.04.5/ubuntu-14.04.5-server-i386.iso




