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

As always, even with personal projects, setting out scope and requirements are the first step to have an acutal idea of what I want to create. These are a bit more loose than I prefer my requirements... but here is what I came up with for this project.

### Requirements
| Requirement ID|Requirement|
|:---|:-----------|
|REQ-01|The system shall measure the ground speed of the target object at stand-off distances between 2 m and 5m.|
|REQ-02|The system shall measure ground speed with an accuracy of ±2 m/s (or better) across an operational range of 2 m/s to 15 m/s.|
|REQ-03|The total cost for the system (shipping, assembly, everything) shall not exceed $150 USD for the prototype.|
|REQ-04|The system shall record each ground speed measurement paired with a timestamp, maintaining a timestamp accuracy of ±1 s relative to UTC.|
|REQ-05|The system shall acquire and log ground speed measurements at a continuous sampling rate of at least 30 Hz.|
|REQ-06|The system shall operate strictly via non-contact remote sensing, requiring no physical attachment, tethers, tags, or modifications to the target object.|

The verification for this will be done against a .5m / .5m flat metal plate, in an outdoor setting with the object traveling straight towards the system.

## Initial Trades
With these basic requirements set forth, it is time to create the architecture for the system.

### Frequency
The first trade was selecting the carrier frequency. Because REQ-03 caps the entire prototype at $150, the RF front end and antenna need to be fabricated on FR-4 rather than Rogers. I also have to be within ISM bands, so that would be 915 MHz, 2.45 GHz, 5.8 GHz, 24.125 GHz.

To evaluate each band against REQ-02 (2–15 m/s, ±2 m/s accuracy) and REQ-05 (30 Hz logging rate), I calculated the Doppler shift the equation. 

Assuming straight-on travel (so cos(0) = 1) and a non-overlapping 30 Hz processing window (to simplify DSP), the FFT window would have to be 33.3ms (1/30Hz). With this window we can calculate our error due to the approximations of these windows via rearanging the equatuion to solve for velocity error and inputting in 30hz.

| ISM Band | Doppler Shift (2–15 m/s) | Cycles in 33.3 ms (at 2 m/s) | Error due to window approximation | Approx. Patch Length (FR-4) | Comments |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **915 MHz** | 12.2 – 91.5 Hz | 0.41 | 4.92 m/s | ~80 mm | Fails REQ-02 with simple DSP|
| **2.45 GHz** | 32.7 – 245.0 Hz | 1.09 | 1.84 m/s | ~29 mm | Tight accuracy margin and this band is pretty noisy|
| **5.8 GHz** | **77.3 – 580.0 Hz** | **2.58** | **0.78 m/s** | **~12 mm** | **Upper limit on FR-4, but accuracy provides a better margin than 2.45Ghz.** |
| **24.125 GHz** | 321.7 – 2412.5 Hz | 10.72 | 0.19 m/s | ~3.0 mm | Loss tangent on FR-4 would be too great, so can't meet REQ-03 |

**Decision:** **5.8 GHz** sits at a good middle ground within constraints to be doable on FR-4. It provides enough resolution to stay within the 2 m/s accuracy within the desired range. 