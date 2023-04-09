# Overview

The project aims to create a system that allows for remote measurement of environmental data using open-source technologies such as the [BlueZ](url-bluez) Bluetooth stack and the [D-Bus](url-dbus) message bus system. The system will consist of two Raspberry Pis, with one acting as the BlueZ client and the other as the subscriber to an MQTT broker. The BlueZ client Raspberry Pi will use D-Bus calls to read push button values from a Silicon Labs [Thunderboard](url-si-tb-bg22) and publish this data to an MQTT broker running on a PC. The subscriber Raspberry Pi will subscribe to the MQTT broker and use GPIO to trigger a measurement from a [BME280](url-bme280) sensor once a push button signal is received. 

## Goals

* Deploying the BlueZ stack on a hardware platform such as Raspberry Pi using Buildroot.
* Setting up an MQTT broker on the host machine and configuring it to receive messages from RPi1 and forward them to RPi2.
* Developing an I2C driver for measuring data from BME280 sensor.
* Writing application code to trigger measurement using GPIO pins. 

## Motivation

The motivation behind this project is to explore the use of embedded Linux systems in IoT applications. By building a system that uses multiple devices and communication protocols, we aim to gain experience in designing and integrating complex systems. Additionally, by using open source software tools such as BlueZ, MQTT, and WiringPi, we intend to expose ourselves to the different software components that make up an embedded Linux system and how they can be used to build real-world applications.

## Block Diagram

![](https://github.com/ritikar97/final-project-ritikar97/blob/main/AESD_Hardware_Setup.png)


# Target Build System

The build system that will be used for this project is Buildroot. 

# Hardware Platform

The project requires the use of two Raspberry Pi boards and a Thunderboard (EFR32BG22). The hardware will be procured by the team without needing it to borrow it from the department. One Raspberry Pi 3b+ and one Raspberry Pi 4b will be used to host the custom Linux kernels. The Thunderboard will only be used as a Bluetooth server for push buttons. 

# Open Source Projects Used

* [BlueZ](url-bluez)
* [MQTT (Paho Library)](url-paho)

# Previously Discussed Content

* Making custom kernel images with Buildroot (Lectures from week 3)
* Linux Driver Development (Lectures from weeks 5 and 6)

# New Content

* Integration of the custom Linux images into actual hardware
* BlueZ configuration and integration
* MQTT configuration
* I2C Driver

# Shared Material
N/A

# Source Code Organization

* Buildroot Repository will be hosted [here](https://github.com/ritikar97/final-project-buildroot.git).
* Application code Bluetooth will be hosted in a repository [here](https://github.com/hgajapathy/final-project-hgajapathy).  
* Application code for BME280 driver will be hosted in a repository [here](https://github.com/ritikar97/final-project-ritikar97).

# Group Overview

This project is being done in a group of 2. 

## Team project members:

* Harinarayanan Gajapathy <[haga9942@colorado.edu](haga9942@colorado.edu)>  
  * BlueZ stack configuration and integration into buildroot
  * Reading characteristic data from server (Thunderbaord) and publishing to MQTT Broker (PC).

* Ritika Ramchandani <[rira3427@colorado.edu](rira3427@colorado.edu)>  
  * Development and integration of I2C driver into Linux Kernel
  * Application Code to use published MQTT message to control reading of the BME280 sensor.   

# Schedule Page

[Project Schedule](url-schedule)

[url-rpi4b]: https://www.raspberrypi.com/products/raspberry-pi-4-model-b/
[url-rpi3b+]: https://www.raspberrypi.com/products/raspberry-pi-3-model-b-plus/
[url-si-tb-bg22]: https://www.silabs.com/development-tools/thunderboard/thunderboard-bg22-kit?tab=overview
[url-bluez]: http://www.bluez.org
[url-dbus]: https://www.freedesktop.org/wiki/Software/dbus/
[url-bme280]: https://www.sparkfun.com/products/13905
[url-paho]: https://www.eclipse.org/paho/
[url-schedule]: https://github.com/users/hgajapathy/projects/5