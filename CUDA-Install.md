# Install CUDA

This will uninstall de Nouveau driver and replace them with the nvidia driver.

1. ```wget http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1404/x86_64/cuda-repo-ubuntu1404_8.0.44-1_amd64.deb```
2. ```sudo dpkg -i cuda-repo-ubuntu14_04_8.0.44-1_amd64.deb```
3. ```sudo apt-get update```
4. ```sudo apt-get install cuda```
5. ```vim ~/.bashrc ```
6. add ```export PATH=/usr/local/cuda-8.0/bin${PATH:+:${PATH}}```
7. add ```export LD_LIBRARY_PATH=/usr/local/cuda-8.0/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}```
8. add ```export LD_LIBRARY_PATH="/usr/lib/nvidia-367/"${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}```
