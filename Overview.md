# 1. Overview

This project implements real-time hand-gesture recognition using the Infineon
BGT60TR13C 60 GHz FMCW radar.

Gestures supported:
- **Up**
- **Down**
- **Hold**

The pipeline:

1. Radar generates a **Range–Doppler cube**
2. Raspberry Pi converts it into **Range–Time** and **Doppler–Time** projections
3. The Zukimo board receives the processed data over Ethernet
4. A lightweight CNN (compiled via Apache TVM) performs gesture classification
5. The C++ inference application prints or forwards the result

This demo was initially used to control the Chrome Dino game.

![System Setup](images/radar_setup.png)
