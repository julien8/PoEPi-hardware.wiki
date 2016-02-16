This guide will show you how to install the necessary packages on your Raspberry Pi Zero and control WS2812 LEDs using the PoEPi board. This board connects on top of your Raspberry Pi and can provide power to the LEDs and the Raspberry Pi through a POE injected line. 

## Installing Required Software Packages

First you will need to install some packages before we start controlling the WS2812s. Open up a terminal on a Raspberry Pi with an Internet connection and lets get started. 

First we need to grab the packages that will be used to control the LEDs. In this case these packages will come from Github where they are developed by a large community of developers. You can download these files as a .zip package but in this case we will clone them using git. 

```shell
git clone https://github.com/richardghirst/rpi_ws281x
```
Now we need to browse into this directory in our terminal and run the installation process. This will take some time as the installer will have to download several required packages.

```shell
cd rpi_ws281x/python
sudo python setup.py install   
```
if everything ran correctly you will be ready to start programming your LEDs. But first we need to wire them up. This is the easy part as the PoEPi board already has everything on it required. All we need to do is wire the three wires from the LED strip to the PoEPi module. 

![](http://openfet.com/wp-content/uploads/2016/02/pi-connection.png)

Make sure that you are connecting the Ground wire and the 5V wire correctly, connecting these backwards could damage the LEDs.