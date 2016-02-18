## PoEPi Design Guide

The PoEPi is designed to be a template that others can build there own applications on. With the high cost of new home & workplace electrical installations the PoEPi gives you the option to run your own electrical wires (Ethernet Cable) without having to deal with the high voltage normally associated with lighting and appliances. This guide will show you how to create your own PoEPi applications. Before you start there are a few things you will need. 
* An up to date KiCad installation (Windows, Linux, Mac)
* Some knowledge of electrical design and power usage
* An idea to build

# Will your Design Fit

Before getting into it and smashing out your design you first need to consider the following design constraints;
* Design uses less than 10 watts of energy (Watts = Volts * Max Current Draw)
* Uses 5v @1.8A or 3.3v @1A (combination must be less than 10W)
* Fits in under ~100mm^2
* Can be implemented on 2 layers of copper
* Will not have mechanical interference with the Raspberry Pi

# Setting up the Design

first you will need to clone the project from github and open it with KiCad. In the project directory there are multiple boards and you can build on any of them
```shell
git clone https://github.com/julien8/PoEPi-hardware
```