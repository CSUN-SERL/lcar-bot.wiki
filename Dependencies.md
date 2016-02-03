## Summary
It is very important to install all the required dependencies before running any of the code presented in this repository. The required dependencies have been organized by their respective section of the project. 

## ROS
Install ROS Indigo

##UAV Navigation and GCS

* [angles](http://wiki.ros.org/angles)
* [mavros](http://wiki.ros.org/mavros)

## Machine Learning
All the machine learning algorithms implemented in this repository depend on OpenCV version 3.x. By default, ROS (the desktop full install) installs OpenCV 2.4. To upgrade to OpenCV 3.x, it is important to first purge ROS completely. Run the following commands one-by-one in the terminal:

_**Note:** If you installed the base version of ROS, you can skip this step._

    $: sudo apt-get purge ros-*
    $: sudo apt-get purge libopencv
    $: sudo apt-get autoremove

Next, 
    
    