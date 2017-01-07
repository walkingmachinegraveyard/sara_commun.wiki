## Utilisation de la Kinect

1. dans votre repertoire home : `git clone git://github.com/pybrain/pybrain.git`
2. rajouter au ~/.bashrc la ligne : `export PYTHONPATH=~/pybrain:$PYTHONPATH`
3. installation [NITE 1.5.2.23](http://www.openni.ru/openni-sdk/openni-sdk-history-2/) 
4. dans sara_ws/src/sara_commun : `git clone  https://github.com/pirobot/skeleton_markers.git`
5. dans le même repertoire : `git clone https://github.com/parhartanvir/neuro_gesture_kinect.git`
5. dans sara_ws : `catkin_make`

## Update Kinect 2 (Xbox one)

1. https://github.com/code-iai/iai_kinect2
2. roslaunch iai_kinect2 kinect.launch (mettre tf_publish à true)
3.

## Lancer la reconnaissance de gestes

1. `roslaunch skeleton_markers markers.launch`
2. `cd sara_ws/src/sara_commun/neuro_gesture_kinect/data_sets`
3. `rosrun neuro_gesture_kinect gesture_rec_kinect.py `


## Références
### [skeleton_marker](http://wiki.ros.org/skeleton_markers)
### [neuro_gesture_kinect](http://wiki.ros.org/TanvirParhar/neuro_gesture_kinect)
### [documentation NITE](http://www.openni.ru/wp-content/uploads/2013/02/NITE-Algorithms.pdf)
### [sdk Nite et Openni](http://www.openni.ru/openni-sdk/openni-sdk-history-2/)
### [openni_tracker](http://wiki.ros.org/openni_tracker)
