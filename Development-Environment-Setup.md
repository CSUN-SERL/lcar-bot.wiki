## Summary
It is very important to install all the required dependencies before running any of the code presented in this repository. The required dependencies have been organized by their respective section of the project. As a start, we recommend installing Ubuntu 14.04 LTS.

## ROS
Install ROS Indigo Desktop (`ros-indigo-desktop`) as per the instructions [here](http://wiki.ros.org/indigo/Installation). The desktop version (instead of `desktop-full`) is recommended for users looking to work with OpenCV 3.0. ROS comes with OpenCV 2.4 by default and will cause many dependency issues with programs that need version 3.0. We'll install OpenCV 3.0 in a later section.

_Note: ROS can be installed on various different hardware platforms. Choose the right installation instructions based on your platform. For a normal computer with an installation of Ubuntu (13.10 or 14.04), simply choose [Ubuntu](http://wiki.ros.org/indigo/Installation/Ubuntu). Otherwise, [Ubuntu (armhf)](http://wiki.ros.org/indigo/Installation/UbuntuARM) offers instruction for other single board computers such as the Jetson TK1 and the Raspberry Pi._

##UAV Navigation and GCS

* [mavros](http://wiki.ros.org/mavros), [mavros-msgs](http://wiki.ros.org/mavros_msgs)
    * `sudo apt-get install ros-indigo-mavros ros-indigo-mavros-msgs`

## Machine Learning
All the machine learning algorithms implemented in this repository depend on OpenCV version 3.0. This section explains how to compile OpenCV 3.0 and relates ROS packages from source and setup all the dependencies.

_Note: If you had already, installed `ros-indigo-desktop-full` instead of `ros-indigo-desktop`, it is best to completely uninstall ROS and reinstall the correct version of ROS. To purge your system of ROS and OpenCV, please run the following commands one-by-one in the terminal:_

```
sudo apt-get purge ros-*
sudo apt-get purge libopencv
sudo apt-get autoremove
```

Now that you have the correct version of ROS, free of OpenCV 2.4, we can proceed with the installation of version 3.0. Copy and paste the following bash script into a text editor and save it with a name such as `opencv3.bash` file. Now open a terminal and navigate to the directory where you bash file is stored. Execute the script using `./opencv3.bash`.


Theoretically, the following script should download and install ros-indigo-desktop, opencv-3.0 and its dependencies, libuvc from source and its dependencies, and git clone lcar-bot for you. All downloaded files are located in ~/lcar-bot-files. The only left to do at that point is to close and reopen your terminal, navigate to ~/lcar-bot-file/lcar-bot and run catkin_make. Open your editor of choice, copy the script into it and save it as "install-lcar-bot.sh" to your home directory and close. Then chmod +x install-lcar-bot.sh in the terminal, then: /.install-lcar-bot.sh

``` bash

#install ros-indigo-desktop   (not full)
#follow tutorial at ros wiki website
sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
apt-key adv --keyserver hkp://pool.sks-keyservers.net --recv-key 0xB01FA116
apt-get update

apt-get install -qq -y ros-indigo-desktop

rosdep init
rosdep update

echo "source /opt/ros/indigo/setup.bash" >> ~/.bashrc
source ~/.bashrc

apt-get install -qq -y ros-indigo-mavros python-rosinstall


#libusb


mkdir ~/lcar-bot-files
cd ~/lcar-bot-files
wget -N -O libusb.tar.bz2 https://sourceforge.net/projects/libusb/files/libusb-1.0/libusb-1.0.9/libusb-1.0.9.tar.bz2/download
tar jxf libusb.tar.bz2
cd libusb-1.0.9
./configure
make
make install


#libuvc

cd ~/lcar-bot-files
git clone https://github.com/ktossell/libuvc.git
cd libuvc
mkdir build
cmake -D CMAKE_INSTALL_PREFIX=/usr/local ..
make
make install


#opencv
#dependencies first

apt-get install -qq -y libopencv-dev build-essential checkinstall cmake pkg-config yasm libjpeg-dev libjasper-dev libavcodec-dev libavformat-dev libswscale-dev libdc1394-22-dev libxine-dev libgstreamer0.10-dev libgstreamer-plugins-base0.10-dev libv4l-dev python-dev python-numpy libtbb-dev libqt4-dev libgtk2.0-dev libfaac-dev libmp3lame-dev libopencore-amrnb-dev libopencore-amrwb-dev libtheora-dev libvorbis-dev libxvidcore-dev x264 v4l-utils ffmpeg cmake qt5-default checkinstall
wget -N -O opencv-3.0.0.zip http://sourceforge.net/projects/opencvlibrary/files/opencv-unix/3.0.0/opencv-3.0.0.zip/download
unzip opencv-3.0.0.zip -d ~/lcar-bot-files
cd ~/opencv-3.0.0
mkdir build
cd build
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D WITH_GTK=ON -D WITH_TBB=ON -D WITH_V4L=ON -D INSTALL_C_EXAMPLES=ON -D INSTALL_PYTHON_EXAMPLES=ON -D BUILD_EXAMPLES=ON -D WITH_OPENGL=ON ..
make -j$(nproc)
make install

cd ~/lcar-bot-files
git clone http://github.com/kpanesar/lcar-bot.git
cd lcar-bot
 
```

    