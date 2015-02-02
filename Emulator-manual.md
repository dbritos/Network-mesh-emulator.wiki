## Installing the program

The program is written in Python once download in the work directory the requirements to run are:

- VirtualBox instaled with an openwrt virtual machine.
- Vde-Switch with the patch colour.path and the frame_size.patch
- the python library pygtk, gobject, cairo,math, pickle os, netsnmp, time and vboxapi.

With the command:python simmeshv11.py the program must run.

##Runing the program
When the program is running present the first screen, asking for the password it is needed to setup the interfaces in the host machine.
If any work was saved with the option Menu File Save the topology saved is load automatically it is saved in "data.ms".

![Password Screen](https://github.com/dbritos/Network-mesh-emulator/blob/master/pass.png "Password screen")

In the superior bar there are a menu, File, Edit Run/Stop Tools in the following figure is show the menu File.

![File Menu](https://github.com/dbritos/Network-mesh-emulator/blob/master/menufile.png "File menu") 

- The New clear the work-space to begin a new topology.
- Open present a File dialog to choose  a topology file.
- Save Store the current topology in the "data.ms" file.
- Save as permit choose the file to save the topology.
- Quit close all and exit the program. 

The Edit menu shown in the following figure:

![Menu Edit](https://github.com/dbritos/Network-mesh-emulator/blob/master/menuedit.png "Edit menu")

have the following entry:

- Delete Mesh erase current mesh topology
- Delete Nodo erase the Nodes without connections.
- Delete Link erase links that not connect any nodes.
- Edit Wire Show the window "EDIT WIRE" this permit select the properties of the connection.
- Select VM Show the window "SELECT VIRTUAL MACHINE" this show all the virtual machines of VirtualBox and one can select the appropriate VM. 

![Wire setup](https://github.com/dbritos/Network-mesh-emulator/blob/master/wire.png "Wire setup")

The following figure show the windows  "SELECT VIRTUAL MACHINE" with openWrt selected.

![VM select](https://github.com/dbritos/Network-mesh-emulator/blob/master/vm.png "VM select")