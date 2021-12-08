# Overview
This page provides an overview of Venkat's contribution to the AESD Final Project

# Video Outline
 LINK<link>

The video demonstrates:

* Setup of the Raspberry Pi 3B implemented (Socket) Server and its interface with I2C based temperature sensor TMP102
* [Temperature measurement](https://github.com/cu-ecen-aeld/final-project-VenkatTata/blob/master/tempsensor/i2ctemp.c) code walkthrough and integration of `temperature measurement` code as a thread implementation in the [Socket server](https://github.com/cu-ecen-aeld/final-project-VenkatTata/blob/master/server/aesdsocket.c) code
* Configuration, services, and characteristics definition in the [Bluetooth Low Energy Server code](https://github.com/cu-ecen-aeld/final-project-VenkatTata/blob/master/bluez5_utils_5.55/tools/btgatt-server.c) implementation
* Booting up of Raspberry Pi with the minimal OS that was generated and flashed onto the SD card 
* SSH to the Raspberry Pi and Log in as root
* Detection of the sensor on the I2C bus and socket server working
* Detection of Bluetooth adapter and configuring the Raspberry Pi as a server that advertises and connects to Bluetooth LE Clients
* Working of the GATT Server by connecting to it from a Bluetooth Client mobile Application

## Challenges

My most difficult challenges when implementing this project were:

* Setting of the slave device address in the C implementation using `ioctl` before reading from the sensor's registers
* Configuring Buildroot to generate an image that supported Bluetooth implementation
* Understanding the BlueZ stack and D-bus concepts
* Setting up a Bluetooth adapter and bringing up a Bluetooth Low Energy Server
* Implementing C based Bluetooth low energy server that has Health Thermometer service rather than the default Heart Rate Service

## Lessons Learned

The most important topics I learned from this project were:

* The implementation of I2C in user-space using ioctl, read and write command
* Usage of BlueZ utilities and tools to setup and configure Bluetooth server or client
* Command-line implementation of a Low Energy GATT server or a client
* Bluetooth concepts such as services, characteristics, descriptors, and the concept of UUIDs for them