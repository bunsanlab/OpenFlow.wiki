OpenFlow フローエントリ コマンド

### 全ブリッジの状態確認
  # ovs-vsctl show

### ブリッジの作成・削除
  #ovs-vsctl add-br brname<br>
  #ovs-vsctl del-br brname

#### ブリッジ一覧確認
  #ovs-vsctl list-br

### ポートの作成(登録)・削除
  #ovs-vsctl add-port brname eth[]<br>
  #ovs-vsctl del-port bename eth[]

#### ポートの確認
  #ovs-vsctl list-ifaces brname

### OVSポート番号とNICの対応付けの確認
  #ovs-ofctl show brname
```
OFPT_FEATURES_REPLY (xid=0x2): dpid:0000000000000001
n_tables:254, n_buffers:256
capabilities: FLOW_STATS TABLE_STATS PORT_STATS QUEUE_STATS ARP_MATCH_IP
actions: OUTPUT SET_VLAN_VID SET_VLAN_PCP STRIP_VLAN SET_DL_SRC SET_DL_DST SET_NW_SRC SET_NW_DST SET_NW_TOS SET_TP_SRC SET_TP_DST ENQUEUE
 1(eth1): addr:************
     config:     0
     state:      0
     current:    1GB-FD COPPER AUTO_NEG
     advertised: 10MB-HD 10MB-FD 100MB-HD 100MB-FD 1GB-HD 1GB-FD COPPER AUTO_NEG AUTO_PAUSE
     supported:  10MB-HD 10MB-FD 100MB-HD 100MB-FD 1GB-HD 1GB-FD COPPER AUTO_NEG
     speed: 1000 Mbps now, 1000 Mbps max
 2(eth2): addr:************
     config:     0
     state:      0
     current:    1GB-FD COPPER AUTO_NEG
     advertised: 10MB-HD 10MB-FD 100MB-HD 100MB-FD 1GB-HD 1GB-FD COPPER AUTO_NEG AUTO_PAUSE
     supported:  10MB-HD 10MB-FD 100MB-HD 100MB-FD 1GB-HD 1GB-FD COPPER AUTO_NEG
     speed: 1000 Mbps now, 1000 Mbps max
```
### L2Switchとしての動作無効効果
  ovs-vsctl set-fail-mode brname secure<br>
### OpenFlow コントローラの指定
  ovs-vsctl set-controller brname tcp:ipaddress:port

### フローエントリの例
1.VM1からARPのブロードキャストを許可
2.VM1からVM2へARPパケット
3.VM2からVM1へARPパケット
4.VM1からVM2へICMPパケット
5.VM2からVM1へICMPパケット
```
ovs-ofctl add-flow br0 'dl_dst=ff:ff:ff:ff:ff:ff, dl_type=0x0806,priority=0, actions=flood'
ovs-ofctl add-flow br0 'in_port=1, dl_src=00:0c:29:4b:b4:d3, dl_dst=00:0c:29:85:d5:78, dl_type=0x0806, priority=0, actions=output:4'
ovs-ofctl add-flow br0 'in_port=4, dl_src=00:0c:29:85:d5:78, dl_dst=00:0c:29:4b:b4:d3, dl_type=0x0806, priority=0, actions=output:1'
ovs-ofctl add-flow br0 'in_port=1, dl_src=00:0c:29:4b:b4:d3, dl_dst=00:0c:29:85:d5:78, dl_type=0x0800, nw_proto=1, priority=0, actions=output:4'
ovs-ofctl add-flow br0 'in_port=4, dl_src=00:0c:29:85:d5:78, dl_dst=00:0c:29:4b:b4:d3, dl_type=0x0800, nw_proto=1, priority=0, actions=output:1'
```
### 直近にヒットしたフローエントリ確認
ovs-dpctl dump-flows

### フローテーブル全体のカウンタ値 確認
ovs-ofctl dump-aggregate brname

### フローエントリ削除
ovs-ofctl del-flows brname [sentence]<br>
例
```
ovs-ofctl del-flows br0 dl_src=00:0c:29:85:d5:78
```

### フローエントリー 表示

```
ovs-ofctl dump-flows brname
```

### データパスIDをセット
```
ovs-vsctl set bridge brname other-config:datapath-id=0000000000000001
```

### OFSwitchにVersion指定
```
ovs-vsctl set bridge br0 protocols=OpenFlow10,OpenFlow12,OpenFlow13
```

http://komeiy.hatenablog.com/entry/2015/06/26/233746
