##Camera
[[openni2_launch|http://wiki.ros.org/openni2_launch]] 

##Facial recognition
[[cob_people_detection|http://wiki.ros.org/cob_people_detection]]  

##Object recognition
[[Object Recognition Kitchen (ORK)|http://wg-perception.github.io/object_recognition_core/]]

##Lidar
[[hokuyo_node|http://wiki.ros.org/hokuyo_node]]

##Navigation
[[navigation|http://wiki.ros.org/navigation]] 

##Arm

[[jaco_ros|http://wiki.ros.org/jaco_ros]]

##Claw
[[robotiq|http://wiki.ros.org/robotiq]]

##Speech recognizer ([[sara_vocab|https://github.com/WalkingMachine/sara_commun/tree/master/sara_vocab]])
Depends on : [[pocketsphinx|http://wiki.ros.org/pocketsphinx]]

##Text-to-speech ([[wm_tts|https://github.com/WalkingMachine/sara_commun/tree/master/wm_tts]])
Depends on : [[pico2wave|http://askubuntu.com/questions/53896/natural-sounding-text-to-speech]]

##QR code recognition ([[zbar_ros|https://github.com/WalkingMachine/sara_commun/tree/master/zbar_ros]])

##People follower ([[wm_people_follower|https://github.com/WalkingMachine/sara_commun/tree/master/wm_people_follower]])
Depends on : [[leg_detector|http://wiki.ros.org/leg_detector]]

##Planner
-roslaunch sara_description sara_description.launch

-roslaunch wm_arm_driver wm_arm_driver.launch

-rosrun wm_robocup2016 stage1_manipulation.py
