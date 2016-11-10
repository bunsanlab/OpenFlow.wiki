
#Ryu

###Ryuについて基本を、書き連ねる

[日本語ドキュメント](https://osrg.github.io/ryu-book/ja/html/index.html)

###Ryuのソースコードについて
###気づいた事などをメモっていく


/home/ubuntu/.pyenv/versions/3.5.2/lib/python3.5/site-packages/ryu/app  
あたりにサンプルコードがころがっている  

---

ryu/controller/conf_switch.py
を使えばスイッチのIDなどをセットできる?

---

datapath = ev.msg.datapathの意  

from ryu.controller import ofp_event  
から持ってきている  
その中のmsgについては  
from . import eventの中にあるevent.EventBase  
から継承して来ている  
msgには  
msg.datapat = ryu.controller.controller.Datapath  
がある  

---

controller内のeventハンドラ?

1. class EventConfSwitchSet(event.EventBase):
2. class EventConfSwitchDel(event.EventBase):
3. class EventDPBase(event.EventBase):
4. class EventBase(object):
5. class EventRequestBase(EventBase):
6. class EventReplyBase(EventBase):
7. class EventNetworkDel(event.EventBase):
8. class EventNetworkPort(event.EventBase):
9. class EventMacAddress(event.EventBase):
10. class EventOFPMsgBase(event.EventBase):
11. class EventOFPStateChange(event.EventBase):
12. class EventOFPPortStateChange(event.EventBase):
13. class EventTunnelKeyBase(event.EventBase):
14. class EventTunnelPort(event.EventBase):
15. class EventConfSwitchDelDPID(event.EventBase):

---