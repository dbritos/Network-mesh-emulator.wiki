# Welcome to Network mesh emulator wiki!

## Introduction
The purpose of this network emulator is to test evaluate and debug mesh network protocols how the B.A.T.M.A.N.  ADV protocol.
This network emulator is a front end for virtualbox openwrt machines connected trough a vde-switch and wirefilter emulating a wireless link. The front end is writed in python with pygtk gui. The python program monitor the openwrt machines with snmp protocol, showing in the main screen transmited packets for each interface, and originators interfaces for batmam-adv protocol. The vde-switches have tap interfaces connected with the host machine, this permit monitor the packet traffic with the Wire-shark program, the eth0 interface of the openwrt machines are connected to the host via the  vboxnet interface  of the host, in this way is possible to access to the openwrt console for management purpose. 
The mesh is integrate with nodes and wireless connection. Each node diagram is show in the folowing figure.

## Architecture
The architecture is basically compound of two elements Nodos and Links (Wirefilter) as shown in  the figure 1.

![Mesh diagram](https://github.com/dbritos/Network-mesh-emulator/blob/master/mesh.png)

Figure 1

![Vde switch diagram](https://raw.githubusercontent.com/dbritos/Network-mesh-emulator/master/vde2c.png)

Figure 2

##OpenWrt
A standard OpenWrt can be downloaded and configured for[ X86](http://downloads.openwrt.org/barrier_breaker/14.07/x86/generic/). Once that virtual machine is runining some packages must be download (ip, snmpd, tcpdump, netcat, kmod-batman-adv, batctl).

For an automatic configuration of the network interfaces devices setup on boot must be use the following script and save it as './files/etc/rc.local' in your local OpenWrt build directory):

<pre><code>
#!/bin/sh
# pass ip config trough ethernet mac address
RED=$(ifconfig eth1 | sed '1,1!d' | sed 's/.*HWaddr //'| sed 's/.\{11\}://'| sed 's/.\{5\}$//')
NUM=$(ifconfig eth1 | sed '1,1!d' | sed 's/.*HWaddr //'| sed 's/.*://'| sed 's/[\n\ ].*//')
#delete bridge
ifconfig br-lan down
brctl delbr br-lan
#delete eth0
ip link delete eth0
ip addr add 192.168.100.$NUM/24 dev eth0
ip link set dev eth1 mtu 1532 up
ip link set dev eth2 mtu 1532 up
batctl -m bat0 interface add eth1
batctl -m bat0 interface add eth2
ip addr add 192.168.$RED.$NUM/24 dev bat0
ip link set dev bat0 address 90:$NUM:$NUM:$NUM:$NUM:$NUM
ip link set dev bat0 up
batctl -m bat0 originators

</code></pre>

In virtualBox is difficult to pas the IP address for the interfaces this is accomplished setting the mac address in VirtualBox and int the "rc.local" script read the mac address and  set the ip in the interfaces.

##VirtualBox

The VirtualBox version must by 4.3 or higher.
To verify VDE-Switch support in the network windows select in Attached to: "Generic Driver"  in the Name: box verify that exist VDE.
The configuration of the virtual machines openwrt is made trough console with the VBoxManage command.

