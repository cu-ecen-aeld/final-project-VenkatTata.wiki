# Project Overview
## Project Definition
This project aims to develop a prototype of a remote temperature monitoring system. The server (Raspberry Pi) configured with a kernel image generated using Buildroot transmits the read temperature values to a remote client configured with a kernel image generated using Buildroot. The client displays the temperature values on the LCD. Also on the client-side, a LED indicator can be configured to serve as an alarm or report the connection status of the client. The prototype is capable of being used in any scenario such as monitoring the temperature of data center server rooms, greenhouses, or residential indoors. Also, the server can operate as a BlueTooth Low-Energy (LE) device (server) that transfers (notifies) temperature value as a characteristic via Bluetooth to the BlueTooth Client. The server is Low Energy because it is resource constrained(power-constrained), whereas the client (App) does not have any such constraint.

## Goals
Develop the root file system for the ARM architecture embedded device using **BUILDROOT**  
* Implementing I2C driver  
* Implementing GPIO driver  
* Implementing Server - Client Interface using socket implementation  
* Implementing a Bluetooth LE server that sends the temperature values to the BlueTooth client (App)

## Motivation
* To implement the build root concepts we learned in the ECEN 5713 Advanced Embedded Software Development class on real hardware  
* Develop and configure the driver interface for the I2C sensor and handle GPIOs   
* Implement Bluetooth LE to provide the additional features of being able to monitor temperature values via Bluetooth on a mobile device(Bluetooth client).

## Block Diagram
![Final Project Block Diagram](https://github.com/cu-ecen-aeld/final-project-VenkatTata/blob/master/AESD_updated_block_diagram.jpeg)

# Target Build System
Buildroot will be used as a target build system on both server and client.

# Hardware Platform
1. Raspberry Pi
2. TMP102 - Temperature Sensor (I2C)
3. LCD

# Open Source Projects Used
[Buildroot](https://github.com/buildroot/buildroot) is an open-source project used. Also, the [Bluez](https://git.kernel.org/pub/scm/bluetooth/bluez.git/tree/) utilities and tools are used for the creation of the BlueTooth Low Energy server. [Libgpiod](https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git/) and [WiringPi](https://github.com/WiringPi/WiringPi) are used for the GPIO interface and LCD interface respectively.

# Previously Discussed Content
We will use the Socket Server Application Code which we have developed as a part of our course assignment. Also, the Buildroot build system done in Assignment 4 will be referenced to generate an image for RaspberryPi.

# New Content
1. Socket communication between both Raspberry Pi boards.
2. I2C interface.
3. Bluetooth communication between server RPi and a Bluetooth client (mobile App)
4. GPIO driver

# Shared Material
TMP 102 Sensor - Used in Midhun's PES Project.

# Source Code Organization
Server Buildroot Repository with Temperature Sensor Interface hosted at [Server Repository](https://github.com/cu-ecen-aeld/final-project-VenkatTata)  
Client Buildroot Repository with Display implementation hosted at - [Client Repository](https://github.com/cu-ecen-aeld/final-project-midhun9)  
Repository with server-client common code - [Shared Repository](https://github.com/cu-ecen-aeld/final-project-support-midhun-venkat)  

# Group Overview
## Team project members:
Midhun Kumar Koneru:
* Implementing the Buildroot client socket and necessary communication interface with the server socket  
* Interface LCD  
* Implement GPIO driver  

Venkat Tata:
* Implementing the Buildroot server socket and necessary communication interface with the client socket  
* Implement I2C interface and configure the temperature sensor  
* Implementing Bluetooth LE communication interface and notify the client with temperature values read by the server

# Schedule Page
Click [here](https://github.com/cu-ecen-aeld/final-project-VenkatTata/wiki/Final-Project-Assignment-Schedule-Page) for the project schedule page.

# Student Video Demos
[Midhun's Final Project Video](https://github.com/cu-ecen-aeld/final-project-midhun9/wiki/Midhun's-Final-Project-Video)  
[Venkat's Final Project Video](https://github.com/cu-ecen-aeld/final-project-VenkatTata/wiki/Venkat's-Final-Project-Video)