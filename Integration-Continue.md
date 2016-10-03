# Integration continue

Nous roulons un système d'integration continue qui roule des test automatisé sur tout le code dans sara_commun.

Le système ce trouve sur travis-ci.org. [Integration Continue](https://travis-ci.org/WalkingMachine/sara_commun)

Les étapes que le système roule sont présent dans le fichier .travis.yml

Les étapes sont:

1. Setup des variables d'environement
2. Installation de ROS
3. Crée le Workspace
4. catkin_make
5. Test automatiser