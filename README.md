# Automatic Solar Panel Cleaning System

Graduation project. This repository documents the design and the prototype.

## The problem

Solar panels lose output as dust and sand settle on the glass, and in a dry, dusty climate that happens quickly. Cleaning a rooftop array by hand is slow, uses a lot of water, and puts someone on a roof or a ladder to do it.

## What was built

A cleaning carriage that runs along the frame of the panel and cleans the glass with a rotating brush.

- ESP32 as the controller
- rail-mounted carriage driven by a motor
- rotating brush on its own motor
- optional water pump for a wet clean
- relay board to switch the pump and the motors
- limit switches at both ends of the rail to stop the carriage and reverse it
- power regulation to run the logic and the motors from one supply
- schematic and PCB work for the control board

## How it runs

The carriage starts at one end of the rail and drives along the panel while the brush turns. The ESP32 reads the limit switches, switches the relays, and can run a cleaning cycle on a timer.

## What I did

- Designed the mechanical layout: rail, carriage and brush mount
- Produced a 3D model of the assembly
- Designed and built the control electronics
- Wrote the ESP32 firmware for the carriage, the brush, the pump and the limit switches
- Assembled and tested the prototype

## Components

- ESP32 development board
- DC motors for the carriage and the brush
- Relay module
- Limit switches
- Water pump (optional)
- Voltage regulation for the logic and the motor supply
- Rail and carriage hardware

## Outcome

The project produced a working prototype that cleans the panel along the rail, plus a 3D design of the assembly.

## About this repository

This repository documents the project: the problem, the design, the hardware and how it works. It does not contain the firmware or the mechanical design files. The code and the design files are available on request.
