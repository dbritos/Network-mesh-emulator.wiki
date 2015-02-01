# Welcome to Network mesh emulator wiki!

## Introduction
This network simulator is a front end for virtualbox openwrt machines connected trough a vde-switch and wirefilter emulating a wireless link. The front end is writed in python with pygtk gui. The python program monitor the openwrt machines with snmp protocol, showing in the main screen transmited packets for each interface, and originators interfaces for batmam-adv protocol.The vde-switches have tap interfaces with the host machine, this permit access from the host machine to the openwrt machines and monitor the packet traffic with the Wire-shark program, is possible to access to the openwrt console for any purpose. 


![Vde switch diagram](https://raw.githubusercontent.com/dbritos/Network-mesh-emulator/master/vde2c.png)