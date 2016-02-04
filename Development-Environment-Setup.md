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
    