---
title: "STRATOS FC"
github: "https://github.com/hardware-master/StratosFC"
description: "A simple easy to make FC that deploys a parachute at apogee of a bottle rocket that also records and displays the altitude. I am building it because I want to get into high powered rocketry and want to practicing making a custom flight computer on a smaller and simpler scale to learn PCB design."
created_at: "2026-12-07"
total_time: "2h"
---

# December 8, 2026: Prototyped the circuit
<!-- fabricate:entry 5155 -->

I prototyped parts of the circuit out of what I have exsisting on hand on a breadboard. I do not have an buzzer on hand or SD card reader on hand so I did not include them here. I had connected onboard a GravityI2C H3LIS200DL Accelerometer which measured up to 200G, a budget esp32c3, a 0.91 inch oled and a bmp280 barometer onboard. Then I downloaded each respective library and flashed the example codes individually to the system to test for functionality. Initially I struggled to get the BMP to talk to the adafruit library, but after reserch, I found out that I needed to modify the library by changing the defult IIC adress as the adafriut library is designed for their own breakout board. I did the quick fix in VS code. Another result of this was that the gravity H3LIS200DL was not fit for purpose here, as even on the finest resolution, the steps were in increments of 1G, which is not good for apogee detection and the entire sensor breakout board is quite large and only has the 'grove' connctor which ment I can not mount it on a PCB. Therefore I will have to source another accelerometer that can do finer resolution while still being able to hopefully capture the ascent without clipping.

![](https://fabricate.hackclub-assets.com/b1f5bb8c1e3c799578544caadab0febd6207337ef227ab6677b5daaad9b228f0/image-png/image.png)

**Total time spent: 2h**
