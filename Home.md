# Welcome to Network mesh emulator wiki!

## Introduction
This network simulator is a front end for virtualbox openwrt machines connected trough a vde-switch and wirefilter emulating a wireless link. The front end is writed in python with pygtk gui. The python program monitor the openwrt machines with snmp protocol, showing in the main screen transmited packets for each interface, and originators interfaces for batmam-adv protocol. The vde-switches have tap interfaces connected with the host machine, this permit monitor the packet traffic with the Wire-shark program, the eth0 interface of the openwrt machines is connected to the host via the interface vboxnet of the host in this way is possible to access to the openwrt console for management purpose. 
The mesh is integrate with nodes and wireless connection. Each node diagram is show in the folowing figure.


![Vde switch diagram](https://raw.githubusercontent.com/dbritos/Network-mesh-emulator/master/vde2c.png)

There are two vde-switch connected to each openwrt machine, one for 2.4GHz connection and the other for 5.0 GHz connections. The vdezswitch ha e a patch for colorfull.