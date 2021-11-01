# Project Overview
## Project Definition
This project aims to develop a prototype of a remote temperature monitoring system. The server (Raspberry Pi) configured with a kernel image generated using Buildroot transmits the read temperature values to a remote client configured with a kernel image generated using Buildroot. The multithreaded client uses message queues to implement Inter-Process Communication and displays the temperature values on the LCD. Also on the server-side, an LED indicator can be configured to serve as an alarm or report the status of the server. The prototype is capable of being used in any scenario such as monitoring the temperature of data center server rooms, greenhouses, or residential indoors.

## Goals

## Motivation
To implement the build root concepts we learned in the class on real hardware.
Develop driver interface for I2C sensor.
Message Queue

# Target Build System
Buildroot will be used as a target build system on both server and client.

# Hardware Platform
1. Raspberry Pi
2. TMP102 - Temperature Sensor (I2C)
3. LCD

# Open Source Projects Used
As of now, we did not plan to use any open-source projects. If any project is used, we will update it here.

# Previously Discussed Content
We will use the Socket Server Application Code which we have developed as a part of our course assignment.
# New Content
1. Socket communication between both Raspberry Pi boards.
2. I2C interface.

# Shared Material
TMP 102 Sensor - Used in Midhun's PES Project.

# Source Code Organization
Buildroot Repository - [Link](https://duckduckgo.com).
I2C driver and application code - [Link](https://duckduckgo.com).

# Group Overview
## Team project members:
Midhun Kumar Koneru:
Venkat Tata:

# Schedule Page
[Link](https://duckduckgo.com) to project schedule page.