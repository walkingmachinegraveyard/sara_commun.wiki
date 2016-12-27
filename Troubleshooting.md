##[[smach_viewer start, but can't see the graph|http://answers.ros.org/question/172688/ros-indigo-cannot-show-graph-view-on-smach_viewer/?answer=180117#post-id-180117]]
1. change line <b>480</b> of <b>/opt/ros/indigo/lib/python2.7/dist-packages/xdot/xdot.py</b> for 

    ```c++ 
return int(float(self.read_code()))
```

##[[publisher is created but data is not publish on first time|http://answers.ros.org/question/65774/publisher-not-publishing-on-topic/]]
1. add publisher_name.get_num_connections() (python) or publisher_name.getNumSubscribers() (c++) after creating your publisher and wait for it to be at least 1. This will ensure your publisher is created before publishing.
