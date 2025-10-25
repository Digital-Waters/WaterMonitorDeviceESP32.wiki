# Introduction
The Digital Waters Water Quality Monitor (WQM) is a device intended to monitor water quality long-term using a sensor array including a camera, on-board data sotrage, external communications, and a variety of power options.
The ESP32 device described in this wiki is the third incarnation of the WQM (formerly WMD). The original WMD used a Raspberry Pi Zero, a single temperature sensor, and had an internal battery that required disassembly to swap. The second revision of the device used a custom analog circuitry board to support an array of common water sensors (turbidity, ORP, pH, conductivity, dissolved oxygen, and temperature) and supported both the Raspberry Pi Zero and ESP32 Freenove dev board. This third incarnation drops support for the RPi Zero in favor of a much smaller form factor, built-in battery management, power-swapover, remote communications and power options, and dedicated lighting circuitry. 


