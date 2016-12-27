Refer to this : http://duckietown.mit.edu/media/pdfs/1rpRisFoCYUm0XT78j-nAYidlh-cDtLCdEbIaBCnx9ew.pdf

* All modules will be created in "sara_ws/src/sara_api/include/sara_api/module_name.py"
* setup.py is needed in "sara_ws/src/sara_api/setup.py"
* \__init__.py is needed in "sara_ws/src/sara_api/include/\__init__.py
* catkin_make once your module is ready

## Calling the api from another package
* add sara_api in catkin_packages in the CMakeLists.txt of the package you're calling the api from   
* add ros_depend and build_depend in the package.xml
* in your python file, add " from sara_api import * "