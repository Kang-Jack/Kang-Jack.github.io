---
layout: post
title: LEGO IoT Toys for Kids
order: 7
description: Two Arduino LEGO toys for kids — a crane that lifts, and a train crossing light that knows when the train is coming.
tags: [C++, Arduino, LEGO, IoT, Kids, STEM Education, Toys]
img: LEGO-IoT-Toys-title-picture.png
tech: "C++ · Arduino · LEGO"
links: '<a href="https://github.com/Kang-Jack/Crane-Lego">Crane-Lego</a> · <a href="https://github.com/Kang-Jack/TrainLight-Lego">TrainLight-Lego</a>'
permalink: /projects/lego-iot-toys/
repo: https://github.com/Kang-Jack/Crane-Lego
---

C++ · Arduino · LEGO
{: .meta}

Do you like LEGO? Do you like robots? These are two toys we built with LEGO bricks and a little Arduino brain. The Arduino is like a tiny computer. We write small programs for it, and then the toys can move, see, and light up all by themselves!

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
你喜欢乐高吗？你喜欢机器人吗？这是我们用乐高积木和一个小小的 Arduino 大脑做的两个玩具。Arduino 就像一台迷你电脑。我们给它写小程序，然后玩具就能自己动起来、"看"东西、亮起灯来啦！
</div>

## 🏗️ The LEGO Crane

Have you seen a big crane at a building site? It lifts heavy things high into the air. Our LEGO crane can do that too, just smaller!

Inside the crane there is a special motor called a **stepper motor**. It does not spin fast like a toy car. It turns step by step, very slowly and very strongly, like climbing stairs one step at a time. That is perfect for lifting: the crane can pull the string up, hold the load in the air without dropping it, and put it down gently.

You can try it yourself: hook a LEGO brick, a toy car, or even a small apple, and see how heavy a thing your crane can lift!

![LEGO crane](https://raw.githubusercontent.com/Kang-Jack/Crane-Lego/master/images/1.jpg)

![LEGO crane](https://raw.githubusercontent.com/Kang-Jack/Crane-Lego/master/images/2.jpg)

![LEGO crane](https://raw.githubusercontent.com/Kang-Jack/Crane-Lego/master/images/3.jpg)

![LEGO crane](https://raw.githubusercontent.com/Kang-Jack/Crane-Lego/master/images/4.jpg)

![LEGO crane](https://raw.githubusercontent.com/Kang-Jack/Crane-Lego/master/images/5.jpg)

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<strong>🏗️ 乐高起重机</strong><br>你见过建筑工地上的大起重机吗？它能把重东西高高地吊到空中。我们的乐高起重机也能做到，只是小一点！<br><br>起重机里面有一个特殊的电机，叫做<strong>步进电机</strong>。它不像玩具车那样转得飞快，而是一步一步地转，转得很慢、很有力，就像一级一级地爬楼梯。这对吊东西来说再合适不过了：起重机可以把绳子拉上去，把重物稳稳地停在空中不掉下来，再轻轻地放下来。<br><br>你可以自己试试：勾住一块乐高积木、一辆玩具车，甚至一个小苹果，看看你的起重机能吊起多重的东西！<br><br>上面是乐高起重机的照片。
</div>

## 🚦 The LEGO Train Crossing Light

Choo choo! The train is coming! At a real railway crossing, the lights flash red and a barrier comes down, so cars know to stop and wait.

Our LEGO crossing can do the same trick. It has **ultrasonic eyes** (an HC-SR04 sensor). Bats use sound to find their way in the dark, and this sensor does the same: it shouts a tiny sound that people cannot hear, listens for the echo, and measures how far away things are. When the LEGO train comes close, the sensor sees it, and the crossing light turns red. When the train has passed, the light turns green again. You can also control it with a button.

The parts we used:

- 28BYJ-48 stepper motor (the strong, slow motor)
- ULN2003 driver (the motor's helper)
- HC-SR04 ultrasonic distance sensor (the bat eyes)
- Arduino UNO (the tiny brain)

![LEGO train crossing light](https://raw.githubusercontent.com/Kang-Jack/TrainLight-Lego/master/images/1.png)

![LEGO train crossing light](https://raw.githubusercontent.com/Kang-Jack/TrainLight-Lego/master/images/2.png)

![LEGO train crossing light](https://raw.githubusercontent.com/Kang-Jack/TrainLight-Lego/master/images/3.png)

![LEGO train crossing light](https://raw.githubusercontent.com/Kang-Jack/TrainLight-Lego/master/images/4.png)

![LEGO train crossing light](https://raw.githubusercontent.com/Kang-Jack/TrainLight-Lego/master/images/5.png)

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<strong>🚦 乐高火车道口灯</strong><br>呜——呜——！火车来啦！在真正的铁路道口，灯会闪着红光，栏杆会放下来，这样汽车就知道要停下来等一等。<br><br>我们的乐高道口也能玩同样的把戏。它有一双<strong>超声波眼睛</strong>（HC-SR04 传感器）。蝙蝠用声音在黑暗中找路，这个传感器也一样：它喊出一声人听不见的小声音，听回声，就能量出东西有多远。当乐高火车靠近时，传感器"看见"了它，道口灯就变成红色。火车过去之后，灯又变回绿色。你也可以用按钮来控制它。<br><br>我们用到的零件：<br>• 28BYJ-48 步进电机（有力又慢的电机）<br>• ULN2003 驱动器（电机的好帮手）<br>• HC-SR04 超声波测距传感器（蝙蝠眼睛）<br>• Arduino UNO（迷你大脑）<br><br>上面是乐高火车道口灯的照片。
</div>

## Build your own!

Both toys are Arduino projects for kids. If you want to build them, ask a grown-up to help with the wires, then change the program and see what happens. Make the crane lift faster. Make the light flash in rainbow colors. The best part of building toys is inventing your own ideas!

[Crane-Lego on GitHub](https://github.com/Kang-Jack/Crane-Lego) · [TrainLight-Lego on GitHub](https://github.com/Kang-Jack/TrainLight-Lego)

<div style="background:#fff8e1;border-radius:6px;padding:12px 16px;margin:12px 0">
<strong>自己动手做一个！</strong><br>这两个玩具都是给孩子们的 Arduino 项目。如果你想做它们，请大人帮忙接电线，然后改一改程序，看看会发生什么。让起重机吊得更快一点，让灯闪出彩虹的颜色。做玩具最棒的部分，就是想出你自己的新点子！
</div>
