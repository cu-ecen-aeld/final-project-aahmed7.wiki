# Overview

This project aims to develop a smart home with various device that send/receive data from the Raspberry Pi. This can include things like controlling something like a light bulb, or various sensors such as temperature/humidity sensors in different parts of the house that provide the environment information about the room. MQTT will be used for communication and a dashboard designed in nodered will allow the user to interact with the smart home. Some sensors can also be attached directly to the GPIOs.

![rpi-smarthome drawio (1)](https://github.com/cu-ecen-aeld/final-project-aahmed7/assets/6399169/b4714a5d-c345-4de0-9170-9e7b93cf15c8)

# Target Build System

Yocto build system will be used. 

# Hardware Platform

Raspberry Pi 4 will be used for the platform which I have available with me. Board support is available for the Raspberry Pi for the Yocto project via [meta-raspberrypi](https://github.com/agherzan/meta-raspberrypi). The MCUs can be some arduino board or esp8266/esp32 and can be programmed using the arduino framework or the esphome framework.

# Open Source Projects Used

- [meta-raspberrypi](https://github.com/agherzan/meta-raspberrypi)
- [meta-nodered](https://github.com/ChristophHandschuh/meta-node-red)

# Previously Discussed Content

We previously discussed how to set up a Yocto layer, installing Yocto packages, using menuconfig, Linux, etc.

# New Content

New content includes new libraries and layers including gpio, nodered and mqtt.

# Source Code Organization

Yocto Repository will be hosted at [final-project-assignment](https://github.com/aahmed7/final-project-assignment-aahmed7)

Smart-home code will be hosted in in a repository at [final-project-assignment](https://github.com/aahmed7/final-project-assignment-aahmed7)

# Schedule Page

[Schedule](https://github.com/users/aahmed7/projects/3/views/1?groupedBy%5BcolumnId%5D=117690621)