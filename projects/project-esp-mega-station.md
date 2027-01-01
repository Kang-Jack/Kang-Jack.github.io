---
layout: post
title: ESP-Mega-Station
order: 6
description: An IoT platform combining an Arduino Mega's many pins with an ESP12's WiFi.
tags: [Arduino Mega, ESP12, WiFi, IoT, MQTT, IoT Platform, Home Lab]
img: ESP-Mega-Station-title-picture.png
tech: "Arduino Mega · ESP12 · WiFi · IoT"
links: '<a href="https://github.com/Kang-Jack/ESP-Mega-Station">GitHub</a>'
permalink: /projects/esp-mega-station/
repo: https://github.com/Kang-Jack/ESP-Mega-Station
---

Arduino Mega · ESP12 · WiFi · IoT
{: .meta}

An IoT platform that connects an Arduino Mega with an ESP12, combining the Arduino Mega's many powerful pins with the ESP12's WiFi feature.

The Arduino Mega gives you plenty of pins for sensors, displays and other hardware, but it has no WiFi. The ESP12 gives you WiFi, but only a few pins. Connected together, you get both in one platform: the Mega handles the hardware, and the ESP12 handles the network.

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
一个把 Arduino Mega 和 ESP12 连接起来的 IoT 平台，结合了 Arduino Mega 丰富而强大的引脚与 ESP12 的 WiFi 功能。<br><br>Arduino Mega 给你大量引脚，可以接传感器、显示屏和其他硬件，但它没有 WiFi。ESP12 给你 WiFi，但只有很少的引脚。把两者连接在一起，你就在一个平台里同时拥有了两者：Mega 负责硬件，ESP12 负责网络。
</div>

## How the Arduino Mega and ESP12 communicate

The Mega and the ESP12 talk to each other through their **RX and TX IO pins** (serial communication), in both directions:

- **Commands in**: the ESP12 receives the user's command through WiFi, and sends it to the Mega through the RX/TX IO. The Mega then does the work with its many pins — reading sensors, driving displays, controlling hardware.
- **Data out**: when the Mega gets a sensor value, it passes the value to the ESP12 through the RX/TX IO, and the ESP12 sends it through WiFi with the **MQTT protocol** to the MQTT remote server.

In addition, since the ESP12 has big memory at the MB level, it also hosts a **static web page**: it can manage the Web API and provide a management page, so the station can be configured and controlled from a browser.

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<strong>Arduino Mega 和 ESP12 如何通信</strong><br>Mega 和 ESP12 通过各自的 <strong>RX 和 TX IO 引脚</strong>（串口通信）双向对话：<br>• <strong>命令传入</strong>：ESP12 通过 WiFi 接收用户的命令，再通过 RX/TX IO 发送给 Mega。然后 Mega 用它丰富的引脚完成工作——读取传感器、驱动显示屏、控制硬件。<br>• <strong>数据传出</strong>：当 Mega 获取到传感器值时，它通过 RX/TX IO 把数值传给 ESP12，ESP12 再通过 WiFi 以 <strong>MQTT 协议</strong>发送到 MQTT 远程服务器。<br><br>此外，由于 ESP12 拥有 MB 级的大内存，它还托管了一个<strong>静态网页</strong>：可以管理 Web API 并提供管理页面，这样就可以从浏览器配置和控制这个站点。
</div>

## Photos

![ESP-Mega-Station](https://raw.githubusercontent.com/Kang-Jack/ESP-Mega-Station/master/images/1.jpg)

![ESP-Mega-Station](https://raw.githubusercontent.com/Kang-Jack/ESP-Mega-Station/master/images/2.jpg)

![ESP-Mega-Station](https://raw.githubusercontent.com/Kang-Jack/ESP-Mega-Station/master/images/3.jpg)

![ESP-Mega-Station](https://raw.githubusercontent.com/Kang-Jack/ESP-Mega-Station/master/images/4.jpg)

![ESP-Mega-Station](https://raw.githubusercontent.com/Kang-Jack/ESP-Mega-Station/master/images/5.jpg)

[GitHub repo](https://github.com/Kang-Jack/ESP-Mega-Station)

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<strong>照片</strong>：ESP-Mega-Station 的实物照片。
</div>
