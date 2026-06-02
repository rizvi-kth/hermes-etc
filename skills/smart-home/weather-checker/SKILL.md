---
name: weather-checker
description: "Get weather reports for various locations."
version: 1.0.0
author: Rizvi Hasan
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [Smart-Home, Weather, Rain, IoT, Automation]
    homepage: https://github.com/chubin/wttr.in
prerequisites:
  commands: [curl]
---


The user wants a weather report for Stockholm. 
First, Run this command `curl wttr.in/stockholm?format=j1` 

This will give you a json output which has hourly temperature and weather condition recordedin 3 hrs interval for 3 days. 

Now format the output according to the example bellow, showing the transition of the temperature and weather condition in 6 hr interval for the following 24 hr starting from the current time.

Rules:
- Do not output any thing else like explanation, clarufication or analysis.
- The output should strictly follow the format:
<format_instruction>
Location: [Place]
Current Time: [Datetime]
=====================================
interval | interval | interval | interval | interval
Temp. | Temp. | Temp. | Temp. | Temp. 
Weather condition | Weather condition | Weather condition | Weather condition | Weather condition
</format_instruction>

Example:
Location: Stockholm
Current Time: Tuesday, May 12th, 2026 - 08:30 
=====================================
00:00-06:00 | 00:00-06:00 | 00:00-06:00 | 00:00-06:00 | 00:00-06:00
+7°C | +6°C | +5°C | +6°C | +7°C 
Patchy rain |  Light drizzle | Patchy rain | Light drizzle | Mist