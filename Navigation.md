# Sara Navigation

## Étapes pour démarrer la stack de navigation

1. sara_configuration
2. wm_slam
3. wm_2dnav

## Commande terminal pour rouler la navigation en mode test
1. ```roslaunch sara_launch sara_configuration.launch```
2. ```roslaunch sara_launch wm_slam_gmapping.launch```
3. ```roslaunch wm_2dnav move_base.launch```
4. (optionnelle) ```rviz```

Pour donner des commandes par rviz il faut changer le fix frame de base_link a map