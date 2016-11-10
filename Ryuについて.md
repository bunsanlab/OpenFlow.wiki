
#Ryu

###Ryuについて基本を、書き連ねる

[日本語ドキュメント](https://osrg.github.io/ryu-book/ja/html/index.html)

###Ryuのソースコードについて
###気づいた事などをメモっていく


/home/ubuntu/.pyenv/versions/3.5.2/lib/python3.5/site-packages/ryu/app  
あたりにサンプルコードがころがっている  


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


