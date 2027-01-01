---
layout: post
title: ESP12-TemperatureGun
order: 5
description: An ESP12 infrared temperature gun with MLX90614 and BMP280 sensors, OLED display, and low-power design.
tags: [C++, ESP12, IoT, MLX90614, BMP280, OLED, Temperature Measurement, Low Power]
img: ESP12-TemperatureGun-title-picture.png
tech: "C++ · ESP12 · IoT"
links: '<a href="https://github.com/Kang-Jack/ESP12-TemperatureGun">GitHub</a>'
permalink: /projects/esp12-temperature-gun/
repo: https://github.com/Kang-Jack/ESP12-TemperatureGun
---

C++ · ESP12 · IoT
{: .meta}

An ESP12 project: an infrared thermometer together with temperature and atmospheric pressure detection, managed by an ESP-12 chip, with low-energy-consumption hardware design.

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
一个 ESP12 项目：一支红外测温枪，同时检测温度和大气压，由 ESP-12 芯片管理，硬件采用低功耗设计。
</div>

## Sensors

The project uses different sensors for different jobs:

- **MLX90614 infrared thermometer**: detects the temperature of an object from a distance, without touching it — point the gun, push the button, and read the infrared temperature
- **BMP280**: detects the environment temperature and atmospheric pressure around you

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<strong>传感器</strong><br>这个项目用不同的传感器做不同的工作：<br>• <strong>MLX90614 红外测温传感器</strong>：隔着一段距离检测物体的温度，不用接触它——把枪对准目标，按下按钮，就能读出红外温度<br>• <strong>BMP280</strong>：检测你周围的环境温度和大气压
</div>

## Two modes

The machine provides two modes:

- **Simple mode**: for quickly getting the temperature or pressure value — only display the object temperature detected by infrared when the button is pushed, together with the environment temperature and atmospheric pressure
- **Pro mode**: displaying detailed information, with more data on the OLED display

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<strong>两种模式</strong><br>机器提供两种模式：<br>• <strong>简单模式</strong>：快速获取温度或气压值——只显示按下按钮时红外检测到的物体温度，以及环境温度和大气压<br>• <strong>专业模式</strong>：显示详细信息，在 OLED 显示屏上呈现更多数据
</div>

## Design

- All information is managed by an **ESP-12** chip
- **Low energy consumption** hardware design, so the gun can run a long time on battery
- OLED display enabled

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<strong>设计</strong><br>• 所有信息由 <strong>ESP-12</strong> 芯片管理<br>• <strong>低功耗</strong>硬件设计，测温枪靠电池可以运行很长时间<br>• 支持 OLED 显示
</div>

## Photos

![ESP12-TemperatureGun](https://raw.githubusercontent.com/Kang-Jack/ESP12-TemperatureGun/master/png/1.png)

![ESP12-TemperatureGun](https://raw.githubusercontent.com/Kang-Jack/ESP12-TemperatureGun/master/png/2.png)

![ESP12-TemperatureGun](https://raw.githubusercontent.com/Kang-Jack/ESP12-TemperatureGun/master/png/3.png)

![ESP12-TemperatureGun](https://raw.githubusercontent.com/Kang-Jack/ESP12-TemperatureGun/master/png/4.png)

![ESP12-TemperatureGun](https://raw.githubusercontent.com/Kang-Jack/ESP12-TemperatureGun/master/png/5.png)

![ESP12-TemperatureGun](https://raw.githubusercontent.com/Kang-Jack/ESP12-TemperatureGun/master/png/6.png)

![ESP12-TemperatureGun](https://raw.githubusercontent.com/Kang-Jack/ESP12-TemperatureGun/master/png/7.png)

![ESP12-TemperatureGun](https://raw.githubusercontent.com/Kang-Jack/ESP12-TemperatureGun/master/png/8.png)

[GitHub repo](https://github.com/Kang-Jack/ESP12-TemperatureGun)

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<strong>照片</strong>：ESP12-TemperatureGun 的实物与显示效果照片。
</div>
