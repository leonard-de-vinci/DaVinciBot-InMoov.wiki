# Step by step instructions
**Make sure that the hardware is correctly installed before setting the software up.**\
_The following instructions are global instructions, you may have to install some dependencies at each step to make things work._

First you need to make sure that the Jetson is flashed with the last version of JetPack (with CUDA support enabled).\
If not, please follow [this tutorial](https://developer.nvidia.com/embedded/jetpack).

Here are the step by step instructions to set up the robot's software :
1. Install Nginx : `sudo apt-get update && sudo apt-get install nginx`
2. Compile and install mongodb : see [this link](https://github.com/mongodb/mongo/wiki/Build-Mongodb-From-Source)
3. Install Python3 and Pip : `sudo apt-get install python3 python3-pip`
4. Install Gunicorn : `sudo apt-get install gunicorn`
5. Install Git : `sudo apt-get install git`
5. Compile and install ROS : see [this link](http://wiki.ros.org/Installation/Source)
6. Compile and install OpenCV : see [this link](https://www.jetsonhacks.com/2017/04/05/build-opencv-nvidia-jetson-tx2/)
7. Clone the InMoov repository : `git clone https://github.com/leonard-de-vinci/DaVinciBot-InMoov.git && cd DaVinciBot-InMoov`
8. Install the needed Python3 libraries : `sudo pip install -r requirements.txt`
9. Run the following command : `sudo ./deploy.sh`
10. Wait for the reboot and enjoy !