##Table des matières
* [Description du projet](https://github.com/WalkingMachine/sara_commun/wiki/BB_TouchScreen#description-du-projet)
* [Problématiques](https://github.com/WalkingMachine/sara_commun/wiki/BB_TouchScreen#probl%C3%A9matiques)
* [Mise en place](https://github.com/WalkingMachine/sara_commun/wiki/BB_TouchScreen#mise-en-place)
  * [Setup Nfs server](https://github.com/WalkingMachine/sara_commun/wiki/BB_TouchScreen#setup-nfs-server)
  * [Hardware Requis](https://github.com/WalkingMachine/sara_commun/wiki/BB_TouchScreen#hardware-requis)
* [Utilisation](https://github.com/WalkingMachine/sara_commun/wiki/BB_TouchScreen#utilisation)
* [Spécification du Board](https://github.com/WalkingMachine/sara_commun/wiki/BB_TouchScreen#sp%C3%A9cification-du-board)
* [Ressource](https://github.com/WalkingMachine/sara_commun/wiki/BB_TouchScreen#ressource)

##Description du projet
Utiliser l'écrant toutch resistif affin d'afficher des information utiles a propos de S.A.R.A.
Les fichier donner son basé sur ceci: http://www.ti.com/tool/tmdssk3358

##Problématiques
Le kernel viens en plusieurs version pré-compiler et donne le moyen de le construire nous même, cependant le kernel et les outil son vieux et la librairie gcc a changer depuis: `arm-arago-linux-gnueabi- => arm-linux-gnueabihf-`

> ya un probleme avec la solution de nfs si ya une deconection sa gelle , voire rsync pour pt solutioner

Note de Salco
A moins que vous ayez beaucoup de temps devant vous et que vous ayez un excellente maîtrise du cross-compilage sur le BeagleBoardBlack, il est conseiller d'utiliser les images disponible dans le drive qui on déjà été tester.

##Mise en place
###Setup Nfs server
####Server
> Cette partie est inspiré de ce site: https://help.ubuntu.com/community/SettingUpNFSHowTo

Pour éviter de compiler les projets sur le beagleboard black il est nécessaire d’établir un serveur share en local.
faire cette commande pour savoir si vous l'avez d'installez dans le beagleboard:

`dpkg -l | grep nfs-kernel-server`

> Note: La dernière version du package sur le beagleboard  
>     Debian Version: 1:1.2.6-4 Architecture: armhf

si vous ne l'avez pas installer le:  
`apt-get install nfs-kernel-server`

créer un dossier de share:  
`mkdir -p /export/qtprojects `  
Linker le dossier shared avec le reel dossier workspace:  
`mount --bind /home/debian/workspace /export/qtprojects`  
Pour que ce soit permanent ecriver dans le fichier `/etc/fstab` cette commande:  
`/home/debian/workspace /export/qtprojects   none    bind  0  0`  

Afin d'exporter sur le reseau local vous devez ajouter les lignes suivante a `/etc/exports` :  
`/export 192.168.0.0/255.255.255.0(rw,fsid=0,insecure,no_subtree_check,async)`  
`/export/qtprojects 192.168.0.0/255.255.255.0(rw,sync,insecure,no_subtree_check)`  

Redémarrer le service:  
`service nfs-kernel-server restart`  

####Client
Installer le package:  
`apt-get install nfs-common `  
faite la commande suivante pour tout inclure facilement:  
`mount -t nfs -o proto=tcp,port=2049 <nfs-server-IP>:/ /mnt`  
Pour que ce sois permanant au clien ecriver le dans `/etc/fstab` :  
`<nfs-server-IP>:/   /mnt   nfs    auto  0  0`  

###Hardware Requis
 - BeagleBoneBlack
 - Chipsee BeagleBoneBlack expansion board
 - Micro SD card and card reader
 - 5V power adapter
 - Micro USB cable
 - Common serial cable or USB to serial cable
##Utilisation

##Spécification du Board
* 7" Capacitive Touchscreen; 1024 x 600 resolution
* 5-point capacitive touch, with Armorplate Glass
* 3-axis digital accelerometer
* 1 audio out
* 1 mic- or line-in (configurable via Jumper)
* 2 RS232 ports
* 2 RS485 ports
* 1 CAN bus
* Buzzer
* 5 User Keys
* Power button, Reset button and LED's
* 5V DC input

##Ressource
> Tout les documents cité plus bas se trouve dans le google drive de Walking a cette endroit:
> WM/Élé/Divers Documents/Documentation/BBB-EXP-C/