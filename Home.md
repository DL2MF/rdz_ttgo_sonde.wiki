# Welcome to the rdz_ttgo_sonde wiki!

## Introduction

This software turns simple ESP32 boards with SX127x-LoRa-Chip and OLED display into a portable receiver for radiosondes.

Boards that have been successfully tested with RDZ_TTGO_Sonde:

*     TTGO LoRa32 v1.0 (less sensitive than v1.6 boards)
*     TTGO LoRa32 v1.6 (20180606) also named 2.1_V1.6
*     TTGO T-Beam v0.7 (20180711) with 18650 LiIon 
*     TTGO T-Fox  v1.2 (20181106) with CR2032 

The software should automatically configure the OLED ports for the first two boards.

    It is working correctly with the other TTGO T-BEAM / T-Fox board, but auto-configuration does not yet work. You have to manually configure button and display PIN (settings provided in config.txt)

    possibly some other? let me know if you sucessfully use this software on another board, and I will add it here

## Installation

You can find ready to flash .bin-Images and installation instructions for binary images at http://rdzsonde.mooo.com. You'll have to flash the current version directly, OTA upgrade will work only with this version due to an URL change).

Alternatively, the Setup.mp in the main repository explains how to set up the Arduino IDE for compiling and uploading this code to the LoRa32 boards.