#Table des matieres
 * [Info generale](#info_generale)
 * [Specifiquation](#specifiquation)
 * [Connexion](#connexion)

#Info generale
Tout les document utile se retrouve dans les 2 CD contenu dans la boite de l’écran tactile.

#Specifiquation

[ BBEXPDTC70(Resistive touch)](https://svtronics.com/index.php?route=product/product&product_id=52)

[Beagle Bone](http://www.elinux.org/Beagleboard:BeagleBoneBlack)

#Connexion
##Using SSH
Connect the beagle bone to your usb with the micro usb connector.
Open your terminal and write : 
>`ssh wm@192.168.7.12`

Type the typical password. Now you're in the beaglebone, good luck !

##Default config
However, if the beaglebone is factory reset or brand new, the default username is `debian` and the password is `temppwd` so log in with 

>`ssh debian@192.168.7.12`