---
title: "STRATOS FC"
github: "https://github.com/hardware-master/StratosFC"
description: "A simple easy to make FC that deploys a parachute at apogee of a bottle rocket that also records and displays the altitude. I am building it because I want to get into high powered rocketry and want to practicing making a custom flight computer on a smaller and simpler scale to learn PCB design."
created_at: "2026-12-07"
total_time: "3h"
---

# December 8, 2026: Prototyped the circuit
<!-- fabricate:entry 5155 -->

I prototyped parts of the circuit out of what I have exsisting on hand on a breadboard. I do not have an buzzer on hand or SD card reader on hand so I did not include them here. I had connected onboard a GravityI2C H3LIS200DL Accelerometer which measured up to 200G, a budget esp32c3, a 0.91 inch oled and a bmp280 barometer onboard. Then I downloaded each respective library and flashed the example codes individually to the system to test for functionality. Initially I struggled to get the BMP to talk to the adafruit library, but after reserch, I found out that I needed to modify the library by changing the defult IIC adress as the adafriut library is designed for their own breakout board. I did the quick fix in VS code. Another result of this was that the gravity H3LIS200DL was not fit for purpose here, as even on the finest resolution, the steps were in increments of 1G, which is not good for apogee detection and the entire sensor breakout board is quite large and only has the 'grove' connctor which ment I can not mount it on a PCB. Therefore I will have to source another accelerometer that can do finer resolution while still being able to hopefully capture the ascent without clipping.

![](https://fabricate.hackclub-assets.com/b1f5bb8c1e3c799578544caadab0febd6207337ef227ab6677b5daaad9b228f0/image-png/image.png)

**Total time spent: 2h**

# December 8, 2026 (entry 2): Reserched power options
<!-- fabricate:entry 5160 -->

I realised that my previous prototype, built on a breadboard, lacked a dedicated power supply, and there would not be a 5V USB port available on the rocket. Therefore, I need to integrate a LiPo battery system to keep the electronics powered.

However, after researching potential solutions, I realised that, to meet my end-user requirements of making the system safe and easy to use, I cannot assume that potential makers will have access to safe and appropriate LiPo chargers. Nor can I expect them to carefully monitor the battery level to prevent it from dropping below 3.3V.

Therefore, I need to incorporate a charging circuit, a battery management circuit to cut off power when the battery voltage is too low, and a boost converter to increase the output voltage.

Image attached: Power bank module is what I want, (full battery management system) but it is not possible to find one that is widely avaliable and also charges small 400-600mAh lipos at a safe current.

I found that using these as separate modules takes up a considerable amount of space, which conflicts with another key requirement: keeping the system compact. As a result, I decided to use a Seeed XIAO ESP32 series board instead of a generic ESP32 Super Mini, as it integrates battery charging and protection features into a much smaller package.

However, I then realised that the XIAO cannot directly power a servo, as it does not provide a 5V output when running from battery power.

Additionally, power bank modules are relatively difficult to source reliably, and their automatic low-current shutoff feature introduces further complications when powering a low-current system.

I also considered using a 9V battery, as suitable LDO regulators are cheap and widely available. However, 9V batteries are relatively bulky and can weigh up to 60g, making them unsuitable for lightweight water rockets.

Ultimately, I decided to include a LiPo battery with overcharge and over-discharge protection, a compact boost converter, and an inexpensive, compatible charger in the BOM.

![](https://fabricate.hackclub-assets.com/9dd62dcbcef3728f3bd27237ceb069d6c27ef80526e8f63dd0caf6c50944037a/image-png/Screenshot%202026-12-08%20173004.png)

**Total time spent: 1h**
