---
title: "Talpy Den Display"
excerpt: "A 4.3\" touch screen on my desk that shows which of my Claude Code chats are working, which need me and how much of my plan is left, with the time, the weather and Talpy acting them out. My PC sends it everything over USB from Talpy Den, so it needs no Wi-Fi."
collection: projects
project_type: 'personal_project'
order: 2
code: 'https://github.com/wzaielamri/talpy-den-display'
stack: ['ESP32-S3', 'LVGL', 'C/C++', 'Python']
header:
  teaser: 'teasers/talpy_den_display.jpg'
---

[Talpy Den](/projects/talpy_den/) tells me which of my Claude Code chats need me, but only when I look at my panel. So I gave it a screen of its own, next to my keyboard, with Talpy the mole on it. My PC sends it everything over USB, so the board needs no Wi-Fi and holds no passwords or tokens.

<p align="center"><img src="/assets/images/projects/talpy_den_display/photo.jpg" alt="The display on its 3D-printed stand, plugged in over USB: the time, the weather, plan usage and one chat working on an SSH host" width="640" style="max-width:100%;height:auto"></p>

## What it does

- **Jobs:** my chats counted and listed, waiting first. Talpy holds up a sign when one needs me, types while they work and sleeps when it's quiet.
- **Alerts:** full screen when a chat waits for me or finishes.
- **Plan usage:** the 5-hour and 7-day windows of up to two accounts, colored as in Talpy Den.
- **Weather:** Talpy dressed for it (sunglasses, umbrella, beanie…) in front of a live sky, and the next 8 hours. While my PC is off, he follows the forecast from his burrow.
- **Clock face:** a dimmed clock with the weather Talpy when nobody's looking.

<p align="center"><img src="/assets/images/projects/talpy_den_display/normal.png" alt="The main screen: the time, the weather Talpy, plan usage, and the jobs card with Talpy holding up his sign" width="640" style="max-width:100%;height:auto"></p>

<p align="center"><img src="/assets/images/projects/talpy_den_display/weather.png" alt="Talpy in all ten weathers" width="640" style="max-width:100%;height:auto"></p>

<p align="center"><img src="/assets/images/projects/talpy_den_display/alert.png" alt="A full-screen alert: a chat needs me" width="48%">&nbsp;<img src="/assets/images/projects/talpy_den_display/clock.png" alt="The clock face" width="48%"></p>

## How it works

Talpy Den writes my chats and plan usage to a small JSON file; a Python script sends it to the board over USB serial with the time and the weather. Talpy's moves are recorded from Talpy Den's own drawing code and stored in the firmware, so the board only flips through them.

## Hardware and stack

- Elecrow's CrowPanel Advance 4.3" (ESP32-S3, 800×480 touch) on a 3D-printed [stand](https://makerworld.com/en/models/1081930-tablet-studio-stand-adjustable)
- C/C++ with LVGL 9.1 on the board; Python and Node.js on the PC; weather from [Open-Meteo](https://open-meteo.com/)

*An independent project: not affiliated with or endorsed by Anthropic or Elecrow.*
