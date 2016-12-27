##[[API de SARA|Create-a-python-module-for-sara_api]]


##Camera
Depends on : [[openni2_launch|http://wiki.ros.org/openni2_launch]] 

##Facial recognition
Depends on : [[cob_people_detection|http://wiki.ros.org/cob_people_detection]]  

##Object recognition ([[wm_ork|https://github.com/WalkingMachine/sara_commun/tree/master/wm_ork]])
Depends on : [[Object Recognition Kitchen (ORK)|http://wg-perception.github.io/object_recognition_core/]]

##Lidar
Depends on : [[hokuyo_node|http://wiki.ros.org/hokuyo_node]]

##Navigation
Depends on : [[navigation|http://wiki.ros.org/navigation]] 

##Drive ([[wm_odometry_feedback|https://github.com/WalkingMachine/sara_commun/tree/master/wm_odometry_feedback]])
Depends on : [[roboteq_driver|http://wiki.ros.org/roboteq_driver]]

##Arm ([[wm_arm|https://github.com/WalkingMachine/sara_commun/tree/master/wm_arm]])
Depends on : [[jaco_ros|http://wiki.ros.org/jaco_ros]]

##Robotic hand ([[wm_hand|https://github.com/WalkingMachine/sara_commun/tree/master/wm_hand]])
Depends on : [[robotiq|http://wiki.ros.org/robotiq]]

##Speech recognizer ([[sara_vocab|https://github.com/WalkingMachine/sara_commun/tree/master/sara_vocab]])
Depends on : [[pocketsphinx|http://wiki.ros.org/pocketsphinx]]

##Text-to-speech ([[wm_tts|https://github.com/WalkingMachine/sara_commun/tree/master/wm_tts]])
Depends on : [[pico2wave|http://askubuntu.com/questions/53896/natural-sounding-text-to-speech]]

##QR code recognition ([[zbar_ros|https://github.com/WalkingMachine/sara_commun/tree/master/zbar_ros]])
Depends on : [[zbar_ros|http://wiki.ros.org/zbar_ros]]

##Head movement ([[wm_dynamixel_controller|https://github.com/WalkingMachine/sara_commun/tree/master/wm_dynamixel_controller]])
Depends on : [[dynamixel_motor|https://github.com/arebgun/dynamixel_motor]]

##People follower ([[wm_people_follower|https://github.com/WalkingMachine/sara_commun/tree/master/wm_people_follower]])
Depends on : [[leg_detector|http://wiki.ros.org/leg_detector]]

##Arm Planner
-roslaunch sara_description sara_description.launch

-roslaunch wm_arm_driver wm_arm_driver.launch

-rosrun wm_robocup2016 stage1_manipulation.py
