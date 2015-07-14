![OF-Pache_tutorial_NW構成](https://raw.githubusercontent.com/ool-hirahara/of-patch-manager/master/commons/img/OF-Patch%20Stats.png)

<!-- 
（図はOF-Patchを用いた構成例を示しています。  
チュートリアルでは、図のような構成を作成します。）
-->
This figure shows OF-Patch configuration example.  
In this tutorial, we make the same configuration as this figure.

##Set up Virtual Machine and import Virtual Machine Image  

VM image that has finished installation of OF-Patch can be found here.  
* [Virtual Machine Image(zipped)](https://sourceforge.net/projects/of-patch/files/vmimage/)  

_Important:_  
* This can be import into virtualbox.  
* For this VM image, the user name is 'ofpacth' with password 'ofpacth'.  

##Network Configuration

##Install mininet  

_Note:_  
If you use VM image of previous section,this section is not neccessary.  

You need mininet to use OpenFlow controller.  
<!--
（OpenFlowコントローラを使った環境構成のために、  
mininetをインストールします。）  
-->
    cd /tmp  
    git clone git://github.com/mininet/mininet  
    sudo mininet/util/install.sh -a


##Run mininet

You will start the mininet with the following command.

    mkdir ~/mininet
    mv /tmp/of-patch-openflow-controller/ofp_ofc_ryu/tools/mininet_3sw4host_topo.py ~/mininet
    cd ~/mininet  
    sudo python mininet_3sw4host_topo.py  

Check the following message is output:  

    *** Configuring hosts
    host1 host2 host3 host4 
    *** Starting controller
    *** Starting 3 switches
    spine1 leaf1 leaf2 
    Dumping node connections
    spine1 lo:  spine1-eth1:leaf1-eth1 spine1-eth2:leaf2-eth1
    leaf1 lo:  leaf1-eth1:spine1-eth1 leaf1-eth2:host1-eth0 leaf1-eth3:host2-eth0
    leaf2 lo:  leaf2-eth1:spine1-eth2 leaf2-eth2:host3-eth0 leaf2-eth3:host4-eth0
    host1 host1-eth0:leaf1-eth2
    host2 host2-eth0:leaf1-eth3
    host3 host3-eth0:leaf2-eth2
    host4 host4-eth0:leaf2-eth3
    *** Starting CLI:
    mininet> 


##Database settings  

Register the device information in the database by the REST API.  
Use the following script file:
<!--
（図と同様の構成を作るため、REST APIによりデータベースに情報を登録します。  
　登録のためのツールは以下のディレクトリにあります。 ）
-->
`cd /tmp/of-patch-openflow-controller/ofp_ofc_ryu/tools/`  

####Register Device  

We will register the devices information as a previous figure.
<!--
（図の中のホスト、スイッチのようなデバイスを登録します。）  
-->

`./register_devices.sh`  

_Note:_  
The content was as follows.  
See [[Device_mng]] for more information.  
<!--
（Note:シェルの内容は以下のようになっています。  
　APIの詳細については[[Device_mng]]  のページを参照してください。）  
-->
    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'spine1','deviceType':'Spine','datapathId':'0000001432086945','ofcIp':'localhost:28080'}" "http://localhost:18080/ofpm/device_mng/"  
    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'leaf1','deviceType':'Leaf','datapathId':'0000d6611643814c','ofcIp':'localhost:28080'}" "http://localhost:18080/ofpm/device_mng/"  
    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'leaf2','deviceType':'Leaf','datapathId':'0000463203ebe642','ofcIp':'localhost:28080'}" "http://localhost:18080/ofpm/device_mng/"  
    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'host1','deviceType':'Server','datapathId':'','ofcIp':''}" "http://localhost:18080/ofpm/device_mng/"  
    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'host2','deviceType':'Server','datapathId':'','ofcIp':''}" "http://localhost:18080/ofpm/device_mng/"  
    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'host3','deviceType':'Server','datapathId':'','ofcIp':''}" "http://localhost:18080/ofpm/device_mng/"  
    curl -X POST -H "Content-Type:application/json" -d "{'deviceName':'host4','deviceType':'Server','datapathId':'','ofcIp':''}" "http://localhost:18080/ofpm/device_mng/"  

####Register Port  
<!--
各デバイスが持っているポート情報を登録します。  
We will register the port of each devices.  
-->
`./register_ports.sh`  

_Note:_  
The content was as follows.  
See [[Port]] for more information.  
<!--
（Note:シェルの内容は以下のようになっています。  
　APIの詳細については[[Port]]のページを参照してください。）  
-->

    curl -X POST -H "Content-Type:application/json" -d "{'portName':'spine1-eth1','portNumber':1,'band':'10Gbps'}" "http://localhost:18080/ofpm/device_mng/port/spine1"  
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'spine1-eth2','portNumber':2,'band':'10Gbps'}" "http://localhost:18080/ofpm/device_mng/port/spine1"  
    
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'leaf1-eth1','portNumber':1,'band':'10Gbps'}" "http://localhost:18080/ofpm/device_mng/port/leaf1"  
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'leaf1-eth2','portNumber':2,'band':'1Gbps'}" "http://localhost:18080/ofpm/device_mng/port/leaf1"  
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'leaf1-eth3','portNumber':3,'band':'1Gbps'}" "http://localhost:18080/ofpm/device_mng/port/leaf1"  
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'leaf2-eth1','portNumber':1,'band':'10Gbps'}" "http://localhost:18080/ofpm/device_mng/port/leaf2"  
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'leaf2-eth2','portNumber':2,'band':'1Gbps'}" "http://localhost:18080/ofpm/device_mng/port/leaf2"  
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'leaf2-eth3','portNumber':3,'band':'1Gbps'}" "http://localhost:18080/ofpm/device_mng/port/leaf2"  
    
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'host1-eth0','portNumber':1,'band':'1Gbps'}" "http://localhost:18080/ofpm/device_mng/port/host1"  
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'host2-eth0','portNumber':1,'band':'1Gbps'}" "http://localhost:18080/ofpm/device_mng/port/host2"  
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'host3-eth0','portNumber':1,'band':'1Gbps'}" "http://localhost:18080/ofpm/device_mng/port/host3"  
    curl -X POST -H "Content-Type:application/json" -d "{'portName':'host4-eth0','portNumber':1,'band':'1Gbps'}" "http://localhost:18080/ofpm/device_mng/port/host4"  

####Register Connection Information  

We will register the connection information for the port of the registered device.　　
<!--
（先ほど登録したデバイスのポートの接続情報を登録します。）  
-->

`./register_connection_information.sh`  

_Note:_  
The content was as follows.  
See [[Connect]] for more information.  
<!--
（Note:シェルの内容は以下のようになっています。  
　APIの詳細については[[Connect]]のページを参照してください。  
-->
    curl -X POST -H "Content-Type:application/json" -d "{'links':[{'band':'10240','link':[{'deviceName':'leaf1','portName':'leaf1-eth1'},{'deviceName':'spine1','portName':'spine1-eth1'}]}]}" "http://localhost:18080/ofpm/physical_topology/connect"  
    curl -X POST -H "Content-Type:application/json" -d "{'links':[{'band':'10240','link':[{'deviceName':'leaf2','portName':'leaf2-eth1'},{'deviceName':'spine1','portName':'spine1-eth2'}]}]}" "http://localhost:18080/ofpm/physical_topology/connect"  
    curl -X POST -H "Content-Type:application/json" -d "{'links':[{'band':'1024','link':[{'deviceName':'host1','portName':'host1-eth0'},{'deviceName':'leaf1','portName':'leaf1-eth2'}]}]}" "http://localhost:18080/ofpm/physical_topology/connect"  
    curl -X POST -H "Content-Type:application/json" -d "{'links':[{'band':'1024','link':[{'deviceName':'host2','portName':'host2-eth0'},{'deviceName':'leaf1','portName':'leaf1-eth3'}]}]}" "http://localhost:18080/ofpm/physical_topology/connect"  
    curl -X POST -H "Content-Type:application/json" -d "{'links':[{'band':'1024','link':[{'deviceName':'host3','portName':'host3-eth0'},{'deviceName':'leaf2','portName':'leaf2-eth2'}]}]}" "http://localhost:18080/ofpm/physical_topology/connect"  
    curl -X POST -H "Content-Type:application/json" -d "{'links':[{'band':'1024','link':[{'deviceName':'host4','portName':'host4-eth0'},{'deviceName':'leaf2','portName':'leaf2-eth3'}]}]}" "http://localhost:18080/ofpm/physical_topology/connect"  

Database setting is now complete.  
<!--
（これでデータベースへの設定は完了です。）  
-->
##Verification

In your web browser, go to "*http://\<your_ip_address\>*".  

_Note:_  
* *\<your_ip_address\>* depends on the environment.  
* If you use VM image of previous section, *\<your_ip_address\>* is **192.168.1.48**.  
  
![GUI_初期状態](https://raw.githubusercontent.com/ool-hirahara/of-patch-manager/master/commons/img/GUI_1.png)

This is OF-Patch GUI.  
Host and port information that you just registered has been output.  
<!--
（図はOF-PatchのGUIです。  
　先ほど登録したホストとポート情報が出力されています。）
-->
We try to check the flow table of the leaf and spine from mininet.  
Not registed anything to the flow table.  
<!--
（mininetからleafとspineのフロー情報を確認してみます。  
　まだフローは入っていない状態です。）  
-->
    mininet> dpctl dump-flows --protocol OpenFlow13
    *** spine1 ------------------------------------------------------------------------
    OFPST_FLOW reply (OF1.3) (xid=0x2):
     cookie=0x0, duration=33.788s, table=0, n_packets=15, n_bytes=1170, priority=200 actions=drop
    *** leaf1 ------------------------------------------------------------------------
    OFPST_FLOW reply (OF1.3) (xid=0x2):
     cookie=0x0, duration=33.758s, table=0, n_packets=22, n_bytes=1728, priority=200 actions=drop
    *** leaf2 ------------------------------------------------------------------------
    OFPST_FLOW reply (OF1.3) (xid=0x2):
     cookie=0x0, duration=33.747s, table=0, n_packets=23, n_bytes=1806, priority=200 actions=drop
    

_Note:_  
When checking flow table, you must specify "OpenFlow 13".
<!--
（Note:フロー情報を確認する際はOpenFlow13を指定する必要があることに注意してください。）  
-->
Try ping from host1 to host4.
It does not succeed.
<!--
（ホスト1からホスト4へpingを打ってみます。  
　通りません。）
-->
    mininet> host1 ping host4
    PING 10.0.80.4 (10.0.80.4) 56(84) bytes of data.
    From 10.0.80.1 icmp_seq=1 Destination Host Unreachable
    From 10.0.80.1 icmp_seq=2 Destination Host Unreachable
    From 10.0.80.1 icmp_seq=3 Destination Host Unreachable
    ^C
    --- 10.0.80.4 ping statistics ---
    5 packets transmitted, 0 received, +3 errors, 100% packet loss, time 4008ms
    pipe 3

    
![GUI_接続前](https://raw.githubusercontent.com/ool-hirahara/of-patch-manager/master/commons/img/GUI_2.png)

Click each other port you want to connect on the GUI.  
You get a confirmation screen, click OK.  
After that, click the "commit" button in the upper left.
<!--
（GUI上で接続したいポート同士をクリックします。  
　確認画面が出たら、OKをクリックします。  
　この後、左上の「commit」ボタンをクリックします。）  
-->
![GUI_接続後](https://raw.githubusercontent.com/ool-hirahara/of-patch-manager/master/commons/img/GUI_3.png)

Please make sure that the "Success" is displayed.
<!--
（「Success」が表示されたら成功です。）  
-->
Try ping from host1 to host4 again.
It does success.  
<!--
（ここで、ふたたびhost1からhost4にpingを打ちます。  
　今度はpingが通りました。  ）
-->
    mininet> host1 ping host4
    PING 10.0.80.4 (10.0.80.4) 56(84) bytes of data.
    From 10.0.80.1 icmp_seq=1 Destination Host Unreachable
    From 10.0.80.1 icmp_seq=2 Destination Host Unreachable
    From 10.0.80.1 icmp_seq=3 Destination Host Unreachable
    64 bytes from 10.0.80.1: icmp_seq=5 ttl=64 time=1.30 ms
    64 bytes from 10.0.80.1: icmp_seq=6 ttl=64 time=0.052 ms
    64 bytes from 10.0.80.1: icmp_seq=7 ttl=64 time=0.048 ms
    64 bytes from 10.0.80.1: icmp_seq=8 ttl=64 time=0.053 ms
    64 bytes from 10.0.80.1: icmp_seq=9 ttl=64 time=0.053 ms

Try to check the flow table of the leaf and spine from mininet,  
We are able to see flow entry in flow table.  
<!--
（フローを確認すると、フローが入っていることが確認できます。）  
-->
    mininet> dpctl dump-flows --protocol OpenFlow13
    *** spine1 ------------------------------------------------------------------------
    OFPST_FLOW reply (OF1.3) (xid=0x2):
     cookie=0x0, duration=215.439s, table=0, n_packets=6, n_bytes=532, idle_timeout=65535, priority=800,in_port=1,dl_src=00:00:00:00:00:03 actions=output:2
     cookie=0x0, duration=218.126s, table=0, n_packets=3, n_bytes=126, idle_timeout=65535, priority=800,in_port=1,dl_src=00:00:00:00:00:01 actions=output:2
     cookie=0x0, duration=216.891s, table=0, n_packets=7, n_bytes=574, idle_timeout=65535, priority=800,in_port=2,dl_src=00:00:00:00:00:02 actions=output:1
     cookie=0x0, duration=23685.122s, table=0, n_packets=16, n_bytes=1248, priority=200 actions=drop
    *** leaf1 ------------------------------------------------------------------------
    OFPST_FLOW reply (OF1.3) (xid=0x2):
     cookie=0x0, duration=217.334s, table=0, n_packets=7, n_bytes=574, idle_timeout=65535, priority=800,in_port=1,dl_src=00:00:00:00:00:02 actions=set_field:e2:1f:6a:ab:d0:b6->eth_src,set_field:ee:cd:ec:4f:52:ea->eth_dst,output:2
     cookie=0x0, duration=215.231s, table=0, n_packets=6, n_bytes=532, idle_timeout=65535, priority=800,in_port=2,dl_src=ee:cd:ec:4f:52:ea,dl_dst=e2:1f:6a:ab:d0:b6 actions=set_field:00:00:00:00:00:03->eth_src,set_field:ff:ff:ff:ff:ff:fc->eth_dst,output:1
     cookie=0x0, duration=215.826s, table=0, n_packets=0, n_bytes=0, idle_timeout=600, priority=600,in_port=2,dl_src=ee:cd:ec:4f:52:ea,dl_dst=e2:1f:6a:ab:d0:b6 actions=drop
     cookie=0x0, duration=217.973s, table=0, n_packets=3, n_bytes=126, idle_timeout=65535, priority=800,in_port=2,dl_src=ee:cd:ec:4f:52:ea,dl_dst=ff:ff:ff:ff:ff:ff actions=set_field:00:00:00:00:00:01->eth_src,set_field:ff:ff:ff:ff:ff:fe->eth_dst,output:1
     cookie=0x0, duration=218.827s, table=0, n_packets=0, n_bytes=0, idle_timeout=600, priority=600,in_port=2,dl_src=ee:cd:ec:4f:52:ea,dl_dst=ff:ff:ff:ff:ff:ff actions=drop
     cookie=0x0, duration=303.112s, table=0, n_packets=2, n_bytes=140, priority=400,in_port=2 actions=CONTROLLER:65535
     cookie=0x0, duration=23685.092s, table=0, n_packets=21, n_bytes=1638, priority=200 actions=drop
    *** leaf2 ------------------------------------------------------------------------
    OFPST_FLOW reply (OF1.3) (xid=0x2):
     cookie=0x0, duration=216.544s, table=0, n_packets=7, n_bytes=574, idle_timeout=65535, priority=800,in_port=3,dl_src=e2:1f:6a:ab:d0:b6,dl_dst=ee:cd:ec:4f:52:ea actions=set_field:00:00:00:00:00:02->eth_src,set_field:ff:ff:ff:ff:ff:fd->eth_dst,output:1
     cookie=0x0, duration=217.834s, table=0, n_packets=1, n_bytes=42, idle_timeout=600, priority=600,in_port=3,dl_src=e2:1f:6a:ab:d0:b6,dl_dst=ee:cd:ec:4f:52:ea actions=drop
     cookie=0x0, duration=218.448s, table=0, n_packets=3, n_bytes=126, idle_timeout=65535, priority=800,in_port=1,dl_src=00:00:00:00:00:01 actions=set_field:ee:cd:ec:4f:52:ea->eth_src,set_field:ff:ff:ff:ff:ff:ff->eth_dst,output:3
     cookie=0x0, duration=215.592s, table=0, n_packets=6, n_bytes=532, idle_timeout=65535, priority=800,in_port=1,dl_src=00:00:00:00:00:03 actions=set_field:ee:cd:ec:4f:52:ea->eth_src,set_field:e2:1f:6a:ab:d0:b6->eth_dst,output:3
     cookie=0x0, duration=303.096s, table=0, n_packets=1, n_bytes=42, priority=400,in_port=3 actions=CONTROLLER:65535
     cookie=0x0, duration=23685.077s, table=0, n_packets=22, n_bytes=1728, priority=200 actions=drop

![GUI_切断前](https://raw.githubusercontent.com/ool-hirahara/of-patch-manager/master/commons/img/GUI_4.png)

In order to cut the connection, click the line connecting the port.  
You get a confirmation screen, click OK.  
After that, click the "commit" button in the upper left.  
<!--
（ポートの接続を切ります。  
　接続を切るためには、ポートを結ぶ線をクリックします。  
　確認画面が出たら、OKをクリックします。  
　この後、左上の「commit」ボタンをクリックします。）  
-->
If you check the flow, it is off what had been previously registered.  
<!--
（フローを確認すると、先ほど登録されていたものが消えています。）  
-->
    mininet> dpctl dump-flows --protocol OpenFlow13
    *** spine1 ------------------------------------------------------------------------
    OFPST_FLOW reply (OF1.3) (xid=0x2):
     cookie=0x0, duration=273.785s, table=0, n_packets=6, n_bytes=532, idle_timeout=65535, priority=800,in_port=1,dl_src=00:00:00:00:00:03 actions=output:2
     cookie=0x0, duration=276.472s, table=0, n_packets=3, n_bytes=126, idle_timeout=65535, priority=800,in_port=1,dl_src=00:00:00:00:00:01 actions=output:2
     cookie=0x0, duration=275.237s, table=0, n_packets=7, n_bytes=574, idle_timeout=65535, priority=800,in_port=2,dl_src=00:00:00:00:00:02 actions=output:1
     cookie=0x0, duration=23743.468s, table=0, n_packets=16, n_bytes=1248, priority=200 actions=drop
    *** leaf1 ------------------------------------------------------------------------
    OFPST_FLOW reply (OF1.3) (xid=0x2):
     cookie=0x0, duration=23743.439s, table=0, n_packets=21, n_bytes=1638, priority=200 actions=drop
    *** leaf2 ------------------------------------------------------------------------
    OFPST_FLOW reply (OF1.3) (xid=0x2):
     cookie=0x0, duration=23743.424s, table=0, n_packets=22, n_bytes=1728, priority=200 actions=drop

Try ping from host1 to host4.  
It does not succeed.  
<!--
また、pingも不通となりました。  
-->
    mininet> host1 ping host4
    PING 10.0.80.4 (10.0.80.4) 56(84) bytes of data.
    From 10.0.80.1 icmp_seq=9 Destination Host Unreachable
    From 10.0.80.1 icmp_seq=10 Destination Host Unreachable
    From 10.0.80.1 icmp_seq=11 Destination Host Unreachable