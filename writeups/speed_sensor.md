---
title: 5.8 Ghz Patch Antenna
subtitle: Custom Doppler Effect Speed Sensor
project: speed_sensor
schematic: 
topView: 
date: Dec 2026 - Present
---

## About this Project
I wanted to create an Antenna for a bit of fun; however, I couldn't find an excuss to put a custom one on the car, so here I am making an Doppler Shift Speed Sensor for fun. 

As always, even with personal projects, setting out scope and requirements are the first step to have an engineering justification for decisions. These are a bit more loose than I prefer my requirements... but here is what I came up with for this project.

### Requirements
| Requirement ID|Requirement|
|:---|:-----------|
|SPD-01|The system shall measure the ground speed of the target object at stand-off distances between 2 m and 5m.|
|SPD-02|The system shall measure ground speed with an accuracy of ±2 m/s (or better) across an operational range of 2 m/s to 15 m/s.|
|SPD-03|The total cost for the system (shipping, assembly, everything) shall not exceed $150 USD for the prototype.|
|SPD-04|The system shall record each ground speed measurement paired with a timestamp, maintaining a timestamp accuracy of ±1 s relative to UTC.|
|SPD-05|The system shall acquire and log ground speed measurements at a continuous sampling rate of at least 30 Hz.|
|SPD-06|The system shall operate strictly via non-contact remote sensing, requiring no physical attachment, tethers, tags, or modifications to the target object.|

The verification for this will be done against a .5m / .5m flat metal plate, in an outdoor setting with the object traveling straight towards the system.

### Initial Trades
With these basic requirements set forth, it is time to create the architecture for the system. 
