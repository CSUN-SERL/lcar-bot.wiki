## Summary
This section explains the process used to transition from simulation to testing with live vehicles. It is very important to thoroughly study the safety guidelines before performing any testing with a physical vehicle.

## Mobile Ground Control Station (MGCS) Setup
Before getting started with the project, it is important to have a proper workstation setup with all the required dependencies installed. If you have not already, please follow the development environment setup guide on [this](https://github.com/kPanesar/lcar-bot/wiki/Development-Environment-Setup) page.

**GCS Computer Specifications:**
* **CPU:** Intel Core i7 4770
* **Motherboard:** Asus Z97 Mini ITX w/ WiFi
* **Graphics Card:** EVGA GTX 970
* **Storage:** Samsung 500GB SSD
* **Display:** x2 27" Monitors

## Companion Computer Setup

**Companion Computer Nvidia Jetson TK1 Specifications:**
* CPU: Quad-Core Arm Cortex A15
* 2 GB x16 Memory with 64-bit Width
* 16 GB 4.51 eMMC Memory
* 1 Full-Size HDMI Port
* 1 USB 3.0 Port, A

*See more at [Nvidia's Website](http://www.nvidia.com/object/jetson-tk1-embedded-dev-kit.html)*

For the companion computer, we'll be using the [Jetson TK1](https://developer.nvidia.com/embedded-computing). The Jetson comes pre-installed with Ubuntu 14.04. However, some initial setup has to be completed before it is ready to be integrated into the system. This section details the necessary steps.

![Jetson TK1](http://i.imgur.com/RjPasdz.png?1)

First, change the sources list on the Jetson to get the proper arm packages. The default sources list results in some missing arm packages.
```
deb http://ports.ubuntu.com/ubuntu-ports/ trusty main
deb-src http://ports.ubuntu.com/ubuntu-ports/ trusty main
deb http://ports.ubuntu.com/ubuntu-ports/ trusty-updates main
deb-src http://ports.ubuntu.com/ubuntu-ports/ trusty-updates main
deb http://ports.ubuntu.com/ubuntu-ports/ trusty-security main
deb-src http://ports.ubuntu.com/ubuntu-ports/ trusty-security main
```

#### Connecting the Jetson TK1 to the Pixhawk
1. The first step is to create a serial connection between the Pixhawk and the Jetson TK1. For this, we can use an FTDI cable with some modification to connect the _Telem 2_ port on the Pixhawk to the _USB_ port on the Jetson. Figure 1 details the connection between these two ports.
![FTDI to DF13 6-Pin Connector](http://i.imgur.com/GZC4veF.png)

_Note: Ensure that the SYSID_THISMAV parameter on the FCU firmware matches the tgt_system in the launch file for running mavros. If the two do not agree, some topic will not be published and/or mavros will not work properly._

##Tuning Parameters
Testing with a live vehicle introduces a lot of sensor noise and therefore more drift. This can be alleviated to a certain extent by tuning the vehicle properly. On the PX4 flight stack, the following parameters should be tuned carefully:
* LNDMC_THR_MAX: Multicopter max throttle
* MPC_Z_VEL_MAX: Maximum vertical velocity in AUTO mode and endpoint for stabilized modes (ALTCTRL, POSCTRL).
* [INAV_W_Z_BARO](https://pixhawk.org/firmware/parameters#position_estimator_inav): Weight (cutoff frequency) for barometer altitude measurements.
* ATT_EXT_HDG_M: Set to 2

It is also a good idea to properly trim the RC values so that the vehicle can hover without too much drift.
* RC Channel 3: Throttle
* RC Channel 4: Yaw [Increase RC4_TRIM to Yaw left]
* RC Channel 1: Roll [Increase RC1_TRIM to Roll left]
* RC Channel 2: Pitch [Increase RC2_TRIM to pitch forward]

For Motive Tracker setup, ensure that the yaw is pointing in the right direction!! It is very important. Otherwise, you'll notice a lot of drifting behavior.