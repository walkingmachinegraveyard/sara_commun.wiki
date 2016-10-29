# Install OPENCV

## Cuda must be install before

1. ```git clone https://github.com/opencv/opencv.git```
2. ```git checkout 2.4.13.1```
3. ```sudo apt-get install build-essential```
4. ```sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev```
5. ```sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev```
6. ```cd opencv```
7. ```mkdir release```
8. ```cd release``` 
9. ```cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local ..```
10. ```make```
11. ```sudo make install```