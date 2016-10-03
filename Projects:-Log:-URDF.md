#Table des matières

1. [Lancer le URDF dans RViz](https://github.com/WalkingMachine/sara_commun/wiki/Projects%3A-Log%3A-URDF#lancer-le-urdf-dans-rviz)
2. [Séparation des URDFs](https://github.com/WalkingMachine/sara_commun/wiki/Projects%3A-Log%3A-URDF#s%C3%A9paration-des-urdfs)
3. Structure
4. Mots clés/balises

## Lancer le URDF dans RViz

Pour lancer RViz avec le URDF de S.A.R.A, il faut ouvrir des terminaux pour chacune de ces commandes
* roscore
* roslaunch sara_description sara_description.launch
* roslaunch wm_arm_driver wm_arm_driver.launch
* rviz

Des que RViz est ouvert, il faudra ouvrir le projet de S.A.R.A., qui se trouve dans 
>sara_commun/sara_moveit/launch/moveit.rviz

Si le modele n'est pas visible, il faut changer "Global Options/Fixed Frame" à "base_link"

## Séparation des URDFs

En ce moment, les URDFs de sara sont dans sara_commun/sara_description/urdf/sara.urdf.xacro et robotiq_c2_model_macro.xacro. Ce dernier inclut les informations sur la pince uniquement, tandis que sara.urdf.xacro contient le reste. Pour pouvoir comprendre ce qui manquait a notre URDF pour pouvoir contrôler S.A.R.A dans RViz, j'ai regardée dans l'URDF de base du robot pr2.

Selon la structure des URDFs de pr2, voici la structure d'un robot:

 * Common.xacro : contient des constantes utilisées par tout le projet 
  * valeur initiale des composantes
  * constantes mathématiques comme Pi
  * limites de vélocité
 * pr2.urdf.xacro : 
  * inclut tous les URDFs individuels pour les lier ensemble
 * [composante].urdf.xacro : 
  * inclut les limites des mouvements des composantes (property)
  *inclut les [composante].gazebo.xacro et [composante].transmission.xacro, ainsi que les autres composantes nécessaires (camera, pince, etc)
  *inclut les joints et les liens entre les parties de cette composante (modèle 3D .dae)