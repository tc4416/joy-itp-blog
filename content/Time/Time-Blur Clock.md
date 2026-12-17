---
title: "Time: Blur Clock"
draft: false
---

<div align = "center">
<img src = "IMG_1463.jpg" width = 400px>
</div>

#### Ideation
For my final project, I am making a clock that only shows the time clearly when people are not looking at it. The idea is that when you concentrate on the moment, you forget about time. Time as a concept is also something I personally feel more confused about the more I look into it or think about it. I have had this idea for a long time and made a TouchDesigner version of it during the summer, but this time I want to make a physical clock.
<div align = "center">
<img src = "media/time/time-final.gif" width = 200px>
</div>
When I first imagined my clock during ideation, I pictured it looking somewhat like the famous Lemnos Kehai clock, with an acrylic front piece to create a blurry effect. Some sort of mechanism would drive the clock face closer to and farther from the acrylic to create the blur and clearness, and a tiny camera mounted somewhere on the frame would detect the gaze.
<div align = "center">
<img src = "media/time/time-final2.jpeg" width = 400px>
</div>
When I was doing research, I realized Aidan and Young Min from a previous Time class had already done something similar: blur clock. The way they did it is almost the same as how I imagined it, with a webcam or distance sensor and a linear actuator that moves the clock face closer to or farther from the front panel.

#### Process
**Getting raspberry pi to work.**
This is my first time working with a Pi. It took me quite a long time to understand how it works and to get it working in VS Code, but after I set up the network correctly and figured out how to SSH into it, the connection was pretty stable and it was pretty easy to program through VS Code.
**Finding the MAC address + registering the device to Sandbox**
![[Pasted image 20261130132642.png|294]]
![[Screenshot 2026-11-30 at 1.27.15 PM.png|292]]
#### Camera View Check
`rpicam-still -o test.jpg`

![[IMG_0903.jpeg|192]] ![[Pasted image 20261211175657.png|335]]

#### Gaze Detection
On Aidan and Young Min's website, they mentioned they used the OpenCV library for gaze detection, so I decided to try it out. The code is relatively simple: the camera gets images, detects faces, and then detects eyes. If both eyes are detected, the person is looking into the camera; if not, the person is looking away or nobody is looking.
Trying OpenCV library:
![[Pasted image 20261130143846.png|292]] ![[Pasted image 20261130144120.png|358]]

#### Actuation
I talked to Nasif about how to choose my actuator because I want to keep my clock small and not too bulky. We went through a couple of possible mechanisms, and he ended up suggesting that I look into the 2-phase micro stepper motor from DFRobot. The motor is rated for 80 g, and my clock mechanism weighs around 20 g, so I thought it should work. I paired it with the DRV8833 motor driver because we have them in the shop, and it works great for this motor.
![[Pasted image 20261214114251.png|302]]![[Pasted image 20261214114339.png|279]]

The Vin of the driver is wired to 5V from the Pi, sleep to 3.3V, the four inputs to four different GPIO pins, and the OUT pins to the 4 wires of my stepper.
![[Pasted image 20261214122956.png|425]]

#### Clock Movement & Voltage Regulating
For the clock movement, I simply used a quartz movement purchased on Amazon. I was thinking of just using a battery to power the movement, but with the battery, the whole clock face seemed a bit too heavy for the stepper to move back and forth. So I also tested the LM317T voltage regulator so that the whole system can share one power source. 
![[Pasted image 20261210151541.png|393]]  ![[IMG_1360.jpeg|216]]

![[IMG_1361.mov]]
#### Parts Working Together & Assemblying
![[Pasted image 20261210000353.png|467]]
![[IMG_1369.jpeg|218]]

![[IMG_1363.mov]]
![[IMG_1379.mp4]]




