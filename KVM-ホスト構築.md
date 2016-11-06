## OpenFlowテスト環境 構築手順(VMware Player)


###1. Ubuntu14.04構築(Desktop版)
####1-1 Ubuntu14.04-desktop のインストール
KVM virt-manager を使う場合 Desktop版を使用する(推奨)

###2. LANセグメント作成
VMNICを結線するためのLANセグメントを作成する。
####2-1 Create the LAN Segment
VM Settings -> Hardware -> Network Adapter -> LAN Segments... -> Add
- kvm_eth1-ofs1_eth3
- kvm_eth2-ofs2_eth3
- ofs1_eth2-ofs2_eth3
- ofs2_eth4-xenserver_eth1
- ofs3_eth1-xenserver_eth2
- ofs1_eth1-ofs2_eth1
- ofs3_eth1-ofs2_eth2

###3. KVM構築
  1. Ubuntu14.04構築(Desktop版)のVMを複製し、「kvm」VMを作成。
####2-1 NICの追加(VMware Player)
- NIC1 NAT (Default)
- NIC2 LANSeg (kvm_eth1-ofs1_eth3)
- NIC3 LANSeg (kvm_eth2-ofs2_eth3)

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




