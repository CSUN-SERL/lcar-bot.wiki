## Summary
It is very important to install all the required dependencies before running any of the code presented in this repository. The required dependencies have been organized by their respective section of the project. As a start, we recommend installing Ubuntu 14.04 LTS.

## ROS
Install ROS Indigo Desktop (`ros-indigo-desktop`) as per the instructions [here](http://wiki.ros.org/indigo/Installation). The desktop version (instead of `desktop-full`) is recommended for users looking to work with OpenCV 3.0. ROS comes with OpenCV 2.4 by default and will cause many dependency issues with programs that need version 3.0. We'll install OpenCV 3.0 in a later section.

_Note: ROS can be installed on various different hardware platforms. Choose the right installation instructions based on your platform. For a normal computer with an installation of Ubuntu (13.10 or 14.04), simply choose [Ubuntu](http://wiki.ros.org/indigo/Installation/Ubuntu). Otherwise, [Ubuntu (armhf)](http://wiki.ros.org/indigo/Installation/UbuntuARM) offers instruction for other single board computers such as the Jetson TK1 and the Raspberry Pi._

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
    
    