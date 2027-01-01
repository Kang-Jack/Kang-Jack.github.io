---
layout: post
title: RaspberryPi-PMS5300
order: 4
description: An Air Quality Index monitor using a Raspberry Pi and Plantower PMS5300 sensor.
tags: [Python, Raspberry Pi, IoT, Air Quality, PMS5300, Environmental Monitoring, Home Lab]
img: RaspberryPi-PMS5300-title-picture.png
tech: "Python · Raspberry Pi · IoT"
links: '<a href="https://github.com/Kang-Jack/RaspberryPi-PMS5300">GitHub</a>'
permalink: /projects/raspberrypi-pms5300/
repo: https://github.com/Kang-Jack/RaspberryPi-PMS5300
---

Python · Raspberry Pi · IoT
{: .meta}

An instruction of how to build up an AQI monitor by using a Raspberry Pi and Plantower sensor. The project builds an Air Quality Index monitor with a Raspberry Pi (version 1b in my case) and a Plantower PMS5300 sensor. It is a Python project which can be set up as a startup bash, running automatically when the Raspberry Pi powers up.

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
一份如何用树莓派和 Plantower 传感器搭建 AQI 监测仪的说明。本项目使用树莓派（我用的是 1b 版）和 Plantower PMS5300 传感器构建空气质量指数监测仪。这是一个 Python 项目，可以设置为开机启动脚本，树莓派通电后自动运行。
</div>

## Features

- Detecting the quality and number of particles of different sizes per unit volume:
  - Concentration of PM1.0 / PM2.5 / PM10
  - The number of particles of PM1.0 / PM2.5 / PM10
  - Range of measurement: 0.3 ~ 1.0 / 1.0 ~ 2.5 / 2.5 ~ 10 micrometer (μm); particle number per 0.1L, mass concentration in μg/m³
- Calculate Air Quality Index based on PM2.5 concentration with US and Chinese standards respectively
- Display the result on an LCD, or upload to Yeelink (Wi-Fi connection required)
- Power-saving strategies: by default the AQI monitor runs in active mode for the first 20 minutes, then switches back and forth between working mode and sleeping mode automatically with the embedded power-saving strategy

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<b>功能</b><br>• 检测单位体积内不同尺寸颗粒的质量和数量：PM1.0 / PM2.5 / PM10 的浓度；PM1.0 / PM2.5 / PM10 的颗粒数量；测量范围 0.3 ~ 1.0 / 1.0 ~ 2.5 / 2.5 ~ 10 微米（μm）；颗粒数以每 0.1L 计，质量浓度单位 μg/m³<br>• 分别按美国和中国标准，根据 PM2.5 浓度计算空气质量指数<br>• 结果显示在 LCD 上，或上传到 Yeelink（需要 Wi-Fi 连接）<br>• 省电策略：默认 AQI 监测仪先以活跃模式运行 20 分钟，之后在内置省电策略下自动在工作模式与睡眠模式之间切换
</div>

## Handbook

The how-to book was originally published on GitBook, which is no longer available. Its content lives in the Markdown files in the root of the GitHub repo:

- [Introduction](https://github.com/Kang-Jack/RaspberryPi-PMS5300/blob/master/README.md)
- [AQI](https://github.com/Kang-Jack/RaspberryPi-PMS5300/blob/master/chapter1.md) — US and Chinese AQI standards and the calculation
- [BOM](https://github.com/Kang-Jack/RaspberryPi-PMS5300/blob/master/bom.md) — Raspberry Pi, PMS5300 sensor, LCD 1602, Dupont lines, USB Wi-Fi card (optional)
- [Plantower](https://github.com/Kang-Jack/RaspberryPi-PMS5300/blob/master/plantower.md) — PMS5003/s data definition and sample data
- [Setup Raspberry Pi](https://github.com/Kang-Jack/RaspberryPi-PMS5300/blob/master/pis.md) — release the serial port, prepare the Python environment, auto-start service
- [Put it together](https://github.com/Kang-Jack/RaspberryPi-PMS5300/blob/master/put-it-together.md) — wiring: Plantower PIN1 (5V) to Pi PIN4, PIN2 (GND) to PIN6, PIN3 (SET) to PIN7 (any GPIO), PIN5 (TX) to PIN10 (RX)

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<b>手册</b><br>这本操作手册最初发布在 GitBook 上，现已不可用。其内容保存在 GitHub 仓库根目录的 Markdown 文件中：简介；AQI——美国与中国 AQI 标准及计算方法；物料清单（BOM）——树莓派、PMS5300 传感器、LCD 1602、杜邦线、USB Wi-Fi 网卡（可选）；Plantower——PMS5003/s 数据定义与示例数据；设置树莓派——释放串口、准备 Python 环境、开机自启服务；组装——接线：Plantower PIN1 (5V) 接树莓派 PIN4，PIN2 (GND) 接 PIN6，PIN3 (SET) 接 PIN7（任意 GPIO），PIN5 (TX) 接 PIN10 (RX)。
</div>

## AQI standards and calculation

![Chinese AQI](https://raw.githubusercontent.com/Kang-Jack/RaspberryPi-PMS5300/master/assets/CHNAQIimport.png)

![Chinese AQI table](https://raw.githubusercontent.com/Kang-Jack/RaspberryPi-PMS5300/master/assets/CHNtable.png)

![US AQI standard](https://raw.githubusercontent.com/Kang-Jack/RaspberryPi-PMS5300/master/assets/US-standard.png)

![US AQI table](https://raw.githubusercontent.com/Kang-Jack/RaspberryPi-PMS5300/master/assets/ustable.png)

![AQI calculation](https://raw.githubusercontent.com/Kang-Jack/RaspberryPi-PMS5300/master/assets/Caculation0.png)

![AQI calculation](https://raw.githubusercontent.com/Kang-Jack/RaspberryPi-PMS5300/master/assets/caculation1.png)

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<b>AQI 标准与计算</b>：上图依次为中国 AQI 标准、中国 AQI 表格、美国 AQI 标准、美国 AQI 表格，以及 AQI 计算方法。
</div>

## Bill of materials

![Raspberry Pi](https://raw.githubusercontent.com/Kang-Jack/RaspberryPi-PMS5300/master/assets/Pi1b.png)

![Plantower PMS5300](https://raw.githubusercontent.com/Kang-Jack/RaspberryPi-PMS5300/master/assets/Plantower2.png)

![LCD 1602](https://raw.githubusercontent.com/Kang-Jack/RaspberryPi-PMS5300/master/assets/1602.png)

![Dupont lines](https://raw.githubusercontent.com/Kang-Jack/RaspberryPi-PMS5300/master/assets/line.png)

![USB Wi-Fi card](https://raw.githubusercontent.com/Kang-Jack/RaspberryPi-PMS5300/master/assets/wificard.png)

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<b>物料清单</b>：上图依次为树莓派、Plantower PMS5300、LCD 1602、杜邦线和 USB Wi-Fi 网卡。
</div>

## Plantower data definition

![PMS5003 data definition](https://raw.githubusercontent.com/Kang-Jack/RaspberryPi-PMS5300/master/assets/data1.png)

![PMS5003 data definition](https://raw.githubusercontent.com/Kang-Jack/RaspberryPi-PMS5300/master/assets/data2.png)

Sample data:

![Sample data](https://raw.githubusercontent.com/Kang-Jack/RaspberryPi-PMS5300/master/assets/data3.png)

![Sample data](https://raw.githubusercontent.com/Kang-Jack/RaspberryPi-PMS5300/master/assets/data4.png)

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<b>Plantower 数据定义</b>：上图为 PMS5003 数据定义及示例数据。
</div>

## Put it together

Raspberry Pi pin map (26 pin, same as 40 pin):

![Raspberry Pi pin map](https://raw.githubusercontent.com/Kang-Jack/RaspberryPi-PMS5300/master/assets/26pins.png)

![Plantower pins](https://raw.githubusercontent.com/Kang-Jack/RaspberryPi-PMS5300/master/assets/plantower.png)

| Plantower | Raspberry Pi |
| :--- | :--- |
| PIN1 (5v) | PIN4 (5V) |
| PIN2 (GND) | PIN6 (GND) |
| PIN3 (SET) | PIN7 (Any GPIO Pin) |
| PIN5 (TX) | PIN 10 (RX) |

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<b>组装</b>：树莓派引脚图（26 针，与 40 针相同）与 Plantower 引脚如上图。接线对照：Plantower PIN1 (5v) → 树莓派 PIN4 (5V)；PIN2 (GND) → PIN6 (GND)；PIN3 (SET) → PIN7（任意 GPIO 引脚）；PIN5 (TX) → PIN10 (RX)。
</div>

[GitHub repo](https://github.com/Kang-Jack/RaspberryPi-PMS5300)
