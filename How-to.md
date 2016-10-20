

* [[Setup PS3 bluetooth controller|https://github.com/WalkingMachine/sara_commun/wiki/How-to#setup-ps3-bluetooth-controller-httpshelpubuntucomcommunitysixaxis]]
* [[Plug the drive|https://github.com/WalkingMachine/sara_commun/wiki/How-to#plug-the-drive]]
* [[Connect to BeagleBone Black|https://github.com/WalkingMachine/sara_commun/wiki/Beagle-Bone-Black---Access]]


##Setup PS3 bluetooth controller (https://help.ubuntu.com/community/Sixaxis)
1. sudo apt-add-repository ppa:falk-t-j/qtsixa
2. sudo apt-get update
3. sudo apt-get install sixad
4. Connect your ps3 controller to your computer via usb and run : sudo sixpair
5. Unplug your ps3 controller from the usb cable and run: sixad --start

##Plug the drive
<img src="https://raw.githubusercontent.com/WalkingMachine/sara_commun/gh-pages/images/Connection%20drive.jpeg" width="500" position="center"> 