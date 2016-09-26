##[[1. smach_viewer start, but can't see the smach states|http://answers.ros.org/question/172688/ros-indigo-cannot-show-graph-view-on-smach_viewer/?answer=180117#post-id-180117]]
1. change line <b>480</b> of <b>/opt/ros/indigo/lib/python2.7/dist-packages/xdot/xdot.py</b> for 

    ```c++ 
return int(self.read_code()) -> return int(float(self.read_code()))
```