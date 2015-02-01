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

There are two vde-switch connected to each openwrt machine, one for 2.4GHz connection and the other for 5.0 GHz connections. The vde-switch have a patch for colorfull.