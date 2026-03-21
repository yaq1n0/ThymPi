# ThymPi - Final Year Dissertation Research Project
<b>"An Intelligent Approach to Navigating Environments With Compliant Obstacles"</b>

A research project to develop a proof-of-concept system for using sensor data to augment visual navigation systems used by autonomous robots. 

A visual navigation system can classify objects but it has no context on the properties of an object, this project proves that you can use sensor data to drive intelligent decision-making such that a truly optimal path can be used. 

The final hardware platform was a Raspberry Pi 3 connected to a Pi Camera running OpenCV and MPU6050 IMU, controlling a Thymio using asebamedulla. 

It was able to idenfify the obstacles in its surroundings and test object compliance using IMU readings, using it to determine the truly optimal paths, accounting for obstacle compliance. 

## Setup Guide: 

This setup guide isn't step by step but instead a rough guide to help you get started 
as a lot of the installation process is highly dependent on the platform you intend to run this on. 

**For reference, this is the development environment I used**
<br>Computer: Raspberry Pi 3B+ 
<br>Operating System: Raspberry Pi OS (legacy) 
<br>_note: this is the debian 10 (buster) based version_

**MPU6050 Setup** 
<br>The installation process for this is very simple, simply follow the instructions in the repository
<br>Repository: https://github.com/m-rtijn/mpu6050

**Pi Camera Setup**
<br>In order to setup and enable the Pi Camera interface, follow the instructions at the link below
<br>Pi Camera Documentation: https://picamera.readthedocs.io/en/release-1.13/install.html

**Thymio Interface Setup**
<br>The installation process for this is very well explained in the repository below
<br>GitHub repository: https://github.com/lebalz/thympi

**OpenCV Setup**
<br>The OpenCV install process is very complicated and I suggest you look up the installation process
for your own system.
<br>However, the following article and forum is a good place to get started 
<br>Core Electronics: https://core-electronics.com.au/guides/object-identify-raspberry-pi/
