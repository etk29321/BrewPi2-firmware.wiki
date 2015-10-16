# BrewPi2 Overview

This code is a fork of the BrewPi firmware running on the Particle Photon platform.  It is only tested on the photon as that is the only version of the BrewPi I own.  Because there were fundamental architectural differences, this firmware is not compatible with the standard BrewPi communications protocol.  

## Classes

1. **BrewLink** - BrewPi2 communications stack.  Handles both USB serial and Wifi
2. **DeviceManager and Device Classes** - provide abstraction layer to OneWire GPIO and temp sensors along with the four hardware GPIO ports
3. **PIDs** - Device-independent implementation of a PID.  PIDs is the collection of all defined PID objects
4. **Connections** - Connections provides a flexible way to link GPIO inputs and PIDs to GPIO outputs based of either straight mappings or multiple inputs to one output using boolean logic.
5. **JSON Classes** - JSON.cpp provides classes for JSON objects, arrays, and elements.

## Contents

* [BrewPi2 Communications Protocol](https://github.com/etk29321/BrewPi2-firmware/wiki/BrewPi2-Communications-Protocol)
