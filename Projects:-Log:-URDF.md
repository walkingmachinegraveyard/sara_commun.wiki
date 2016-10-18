#Table des matières

1. [Lancer le URDF dans RViz](https://github.com/WalkingMachine/sara_commun/wiki/Projects%3A-Log%3A-URDF#lancer-le-urdf-dans-rviz)
2. [Séparation des URDFs](https://github.com/WalkingMachine/sara_commun/wiki/Projects%3A-Log%3A-URDF#s%C3%A9paration-des-urdfs)
3. [Structure](https://github.com/WalkingMachine/sara_commun/wiki/Projects%3A-Log%3A-URDF#structure)
4. [Mots clés/balises](https://github.com/WalkingMachine/sara_commun/wiki/Projects%3A-Log%3A-URDF#mots-cl%C3%A9sbalises)

## Lancer le URDF dans RViz

Pour lancer RViz avec le URDF de S.A.R.A, il faut ouvrir des terminaux `CTRL+ALT+T` pour chacune de ces commandes
* roscore
* roslaunch sara_description sara_description.launch
* roslaunch wm_arm_driver wm_arm_driver.launch
* rviz

Des que RViz s'ouvre la premiere fois, il faudra peut-être ouvrir le projet de S.A.R.A., qui se trouve dans 
>sara_commun/sara_moveit/launch/moveit.rviz

Dans le UI de RViz, il faut changer "Global Options/Fixed Frame" à "base_link" et rajouter un objet "RobotModel"

## Séparation des URDFs

En ce moment, les URDFs de S.A.R.A. sont dans sara_commun/sara_description/urdf/sara.urdf.xacro et robotiq_c2_model_macro.xacro. Ce dernier inclut les informations sur la pince uniquement, tandis que sara.urdf.xacro contient le reste. Pour pouvoir comprendre ce qui manquait a notre URDF pour pouvoir contrôler S.A.R.A dans RViz, j'ai regardée dans l'URDF de base du robot pr2.
> $/opt/ros/indigo/share/pr2_description/urdf/

Selon la structure des URDFs de pr2, voici la structure d'un robot:

 * Common.xacro : contient des constantes utilisées par tout le projet 
  * valeur initiale des composantes
  * constantes mathématiques comme Pi
  * limites de vélocité
 * pr2.urdf.xacro : 
  * inclut tous les URDFs individuels pour les lier ensemble
 * [composante].urdf.xacro : 
  * inclut les limites des mouvements des composantes (property)
  * inclut les [composante].gazebo.xacro et [composante].transmission.xacro, ainsi que les autres composantes nécessaires (camera, pince, etc)
  * inclut les joints et les liens entre les parties de cette composante (modèle 3D .dae)

## Structure

La structure de base d'un URDF est identique a celui d'un XML. La seule chose qui va changer, c'est le nom des balises. Le tout est englobé dans une balise `<robot>`. En plus, seul le URDF du robot va contenir le nom `<robot name="sara">`. Voici un exemple de structure:

    <robot name="sara">
     <link name="">
      <visual>
       <geometry>
        <box size="0 0 0"/>
       </geometry>
       <origin xyz="0.0 0.0 0.0" rpy="0.0 0.0 0.0"/>
      </visual>
      <collision>
       <geometry>
        <cylinder length="0" radius="0"/>
       </geometry>
       <origin xyz="0.0 0.0 0.0" rpy="0.0 0.0 0.0"/>
      </collision>
     </link>
     <joint name="" type="">
      <parent link=""/>
      <child link=""/>
      <axis xyz="0 0 0"/>
      <origin rpy="0 0 0" xyz="0 0 0"/>
     </joint>
    </robot>

## Mots clés/balises

Voici une liste qui identifie les balises qui seront utilisées dans le URDF (Ce qui est en gras est obligatoire):

 * `<link>` - Prend en paramètre: name="". Le lien entre 2 joints dans le robot. Cette balise est utilisée pour identifier une constituante physique du robot.
    * `<visual>` - Une sous-balise de link, contient des informations sur l'apparence du lien.
        * `<geometry>` - Contient les informations sur la forme du lien
            * `<mesh>` - Prend en paramètre: **filename**="". Permet d'utiliser un modèle en .dae pour montrer un lien
            * `<cylinder>` - Prend en paramètre: **length**="0" **radius**="0". Utilise un cylindre générique pour montrer un lien
            * `<box>` - Prend en paramètre: **size**="0 0 0" (en xyz). Utilise une boite générique pour montrer un lien
        * `<origin>` - Prend en paramètre: [rpy](https://github.com/WalkingMachine/sara_commun/wiki/Projects%3A-Log%3A-URDF#rpy)="0 0 0" xyz="0 0 0"
    * `<collision>` - Une sous-balise optionnelle de link, contient des informations sur la marge de sécurité de collision du robot (utilise les mêmes sous-balises que `<visual>`
 * `<joint>` - Prend en paramètre: **name**="" [**type**](https://github.com/WalkingMachine/sara_commun/wiki/Projects%3A-Log%3A-URDF#types)="". Un moteur (connexion entre 2 liens).
    * `<parent>` - Prend en paramètre: **link**="". Lien avec l’élément `<link>` parent
    * `<child>` - Prend en paramètre: **link**="". Lien avec l’élément `<link>` enfant
    * `<axis>` - Prend en paramètre: xyz="0 0 0". L'axe de rotation ou de translation (mettre 1 dans un des 3 choix (l'axe x, y ou z) et 0 dans les 2 autres)
    * `<origin>` - Prend en paramètre: [rpy](https://github.com/WalkingMachine/sara_commun/wiki/Projects%3A-Log%3A-URDF#rpy)="0 0 0" xyz="0 0 0".
    * `<limit>` - Prend en paramètre: **effort**="0" lower="0" upper="0" **velocity**="0". Balise obligatoire pour les joints de types revolute et prismatic.
    * `<mimic>` - Prend en parametre: **joint**="" multiplier="0" offset="0". Si deux joints doivent absolument agir ensemble, utiliser cette balise dan un des deux.

###Types
 * fixed - Un "faux joint" qui ne peut pas bouger. Peut ne rien contenir.
 * revolute - Un joint qui fait des rotations sur son axe selon les limites indiquées
 * continuous - Un joint qui fait des rotations sans limites
 * planar - Un joint qui peut bouger perpendiculairement à un axe (translation)
 * prismatic - Un joint qui peut faire des translations selon les limites indiquées
 * floating - Un joint qui peut bouger dans n'importe quelle direction

###RPY
rpy est un acronyme pour "roll pitch yaw", les 3 angles utilisées, en radians, pour indiquer la position des moteurs par défaut.