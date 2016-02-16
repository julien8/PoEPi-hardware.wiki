This guide will show you how to install the necessary packages on your Raspberry Pi Zero and control WS2812 LEDs using the PoEPi board. This board connects on top of your Raspberry Pi and can provide power to the LEDs and the Raspberry Pi through a POE injected line. 

## Installing Required Software Packages

First you will need to install some packages before we start controlling the WS2812s. Open up a terminal on a Raspberry Pi with an Internet connection and lets get started. 

First we will need the Python setuptools packages to help us install the Python packages for controlling the WS2812s

'''
sudo apt-get install python-setuptools
'''

