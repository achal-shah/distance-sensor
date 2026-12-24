# Measuring water level in a sump pump
Experimenting with a laser based time of flight sensor to measure the water level in a sump pump bucket.

## Why?
Three reasons - one is just the curiosity of seeing what is going on.  Second, to work with micro-controllers - getting closer to the metal.  Third, to learn the Rust
language.  Luckily the ESP-32 microprocessor I decided to use has Rust libraries from Espressiff.

## Features
The project has a number of interesting facets, from the sensor to how the data is surfaced.

### Sensor
I am using a VL53L1X laser based distance sensor (a STMicro design, not sure who actually manufactured it).  It has a 16x16 SPAD array (single photon avalanche diode).  It works by emitting photons and measuring the time it takes for them to be reflected back.

My initial experimentation revealed that the readings were not too accurate because the pump equipment in the bucket was in the way.  I narrowed the region of interest (ROI) to a 5x5 array.  This narrowed the field of view to just the water.

### Wi-Fi
The ESP-32 has support for Wi-Fi built in.  The project uses [esp-wifi-provisioning](https://github.com/Dwarf1er/esp-wifi-provisioning.git).  This has support for bringing up a captive portal so that a Wi-Fi SSID and password can be entered.  These are stored in non-volatile memory and can be cleared by pressing the reset button.

### Collecting and processing readings
We take readings from the sensor at a rate of 10 per second.  Here is how they are processed:

1. Each reading is fed into a buffer which holds 3 readings.  With every new reading the oldest is discarded and the add operation returns the median of the 3 readings. If there are insufficient readings at startup, the actual value is returned. This is so that the most recent outliers are eliminated.
2. With each reading, the sensor also tells us if it is valid.  If it is not valid, we up an error counter.
3. We store every tenth reading and error count in a buffer which holds a minute's worth of readings.  After this the error count is reset.

### Surfacing the data
The Espressif library has a crate which implements a small http server.  Using this, we do the following:
- Implement a small web server which serves an html page with embedded javascript.
- Implement a small API with 2 methods: one to return all 60 readings, and one to return the last reading.
- The javascript invokes the APIs to get a minute's worth of data to begin with, and then the latest reading every second.
- The data is displayed on charts using the Charts.js library.

The output looks like this:

![Image](./docs/graphs.png "Readings graphs")

The distance graph gives us the distance between the sensor and the water level.  You can see that when it hits about 200mm, the pump kicks in.  This results in the water level dropping and the distance increasing to a peak of about 320mm.  As more water makes its way into the pit, the level starts rising, leading to a steady drop of the measured distance.  While the pump is active, there is some turbulence which reduces the reliability of the readings.


## TO-DO
1. The wifi provisioning library was cloned locally and the versions of esp-idf-svc and esp-idf-hal
   are updated to versions 0.52.1 and 0.46.2 respectively in a private local repository.  This will be reversed once the actual repo is updated with new versions.
2. Minor change in the file nvs.rs to add mut keyword to a couple of lines.  The compiler will tell you which ones.

## Building

```
   cargo espflash flash --monitor -> This will build and flash, and monitor as well.
   cargo espflash monitor -> This will attach and bring up the monitor
```
