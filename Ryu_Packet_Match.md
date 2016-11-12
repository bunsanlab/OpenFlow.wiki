### フローマッチ条件

#### マッチ記述
```
match = parser.OFPMatch(条件分,)
```

#### マッチ一覧
| Left align | Right align |
|:-----------|------------:|
| This       |        This |
| This       |        This |
| This       |        This |

- metadata : テーブル間で情報を受け渡すために用いられるメタデータ
- eth_dst  :         Ethernetの宛先MACアドレス
- eth_src   :        Ethernetの送信元MACアドレス
- eth_type   :       Ethernetのフレームタイプ
- vlan_vid   :                   VLAN ID
- vlan_pcp   :                   VLAN PCP
- ip_dscp   :            IP DSCP
- ip_ecn    :            IP ECN
- ip_proto  :                    IPのプロトコル種別
- ipv4_src  :                    IPv4の送信元IPアドレス
- ipv4_dst  :                    IPv4の宛先IPアドレス
- tcp_src   :            TCPの送信元ポート番号
- tcp_dst   :            TCPの宛先ポート番号
- udp_src   :            UDPの送信元ポート番号
- udp_dst   :            UDPの宛先ポート番号
- sctp_src  :                    SCTPの送信元ポート番号
- sctp_dst    :              SCTPの宛先ポート番号
- icmpv4_type   :    ICMPのType
- icmpv4_code   :    ICMPのCode
- arp_op     :           ARPのオペコード
- arp_spa   :            ARPの送信元IPアドレス
- arp_tpa  :             ARPのターゲットIPアドレス
- arp_sha   :            ARPの送信元MACアドレス
- arp_tha   :            ARPのターゲットMACアドレス
- ipv6_src  :            IPv6の送信元IPアドレス
- ipv6_dst   :           IPv6の宛先IPアドレス
- ipv6_flabel  :     IPv6のフローラベル
- icmpv6_type  :     ICMPv6のType
- icmpv6_code  :     ICMPv6のCode
- ipv6_nd_target   :     IPv6ネイバーディスカバリのターゲットアドレス
- ipv6_nd_sll  :     IPv6ネイバーディスカバリの送信元リンクレイヤーアドレス
- ipv6_nd_tll  :     IPv6ネイバーディスカバリのターゲットリンクレイヤーアドレス
- mpls_label   :     MPLSのラベル
- mpls_tc     :          MPLSのトラフィッククラス(TC)
- mpls_bos    :          MPLSのBoSビット
- pbb_isid      :        802.1ah PBBのI-SID
- tunnel_id     :        論理ポートに関するメタデータ
- ipv6_exthdr   :    IPv6の拡張ヘッダの擬似フィールド
＃### Output 一覧
- OFPP_IN_PORT  :      受信ポートに転送されます
- OFPP_TABLE   :       先頭のフローテーブルに摘要されます
- OFPP_NORMAL :        スイッチのL2/L3機能で転送されます
- OFPP_FLOOD  :        受信ポートやブロックされているポートを除く当該VLAN内のすべての物理ポートにフラッディングされます
- OFPP_ALL    :        受信ポートを除くすべての物理ポートに転送されます
- OFPP_CONTROLLER  :   コントローラにPacket-Inメッセージとして送られます
- OFPP_LOCAL   :       スイッチのローカルポートを示します
- OFPP_ANY   :         Flow Mod(delete)メッセージやFlow Stats Requestsメッセージでポートを選択する際にワイルドカードとして使用するもので、パケット転送では使用されません