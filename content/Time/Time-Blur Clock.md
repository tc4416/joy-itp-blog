---
title: "Time: Blur Clock"
draft: false
---
**Title option:**
- blur clock / out of time / temporality

I wasn't able to finish this project by the end of the semester because I broke one of my micro stepper motors at the very last assembly step. But my new part is on the way and I will finish it during winter break and update this documentation.
<div align = "center">
<img src = "IMG_1463.jpg" width = 400px>
</div>

#### Ideation
For my final project, I am making a clock that only shows the time clearly when people are not looking at it. The idea is that when you concentrate on the moment, you forget about time. Time as a concept is also something I personally feel more confused about the more I look into it or think about it. I have had this idea for a long time and made a TouchDesigner version of it during the summer, but this time I want to make a physical clock.
<div align = "center">
<img src = "media/time/time-final.gif" width = 200px>
</div>
When I first imagined my clock during ideation, I pictured it looking somewhat like the famous Lemnos Kehai clock, with an acrylic front piece to create a blurry effect. Some sort of mechanism would drive the clock face closer to and farther from the acrylic to create the blur and clear effect, and a tiny camera mounted somewhere on the frame would detect the gaze.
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
```python
import time
import threading

import cv2
import board
import digitalio
from picamera2 import Picamera2
from adafruit_motor import stepper

# ---------- settings ----------
STEPS_PER_MM = 50                      # measured in previous steps
HOME_STEPS = STEPS_PER_MM * 33 + 100   # 1750, always reaches zero
FRONT = STEPS_PER_MM * 32              # clear: 1 mm short of the far stop
BACK = 0                               # blurriest
BLUR_DELAY = 0.01                      # slow drift back while someone looks
CLEAR_DELAY = 0.004                    # faster return to clear
HOLD = 0.4                             # seconds eyes can vanish before it counts as looking away

# ---------- LED  ----------
led = digitalio.DigitalInOut(board.D18)
led.direction = digitalio.Direction.OUTPUT

# ---------- motors ----------
motor_1_coils = (
    digitalio.DigitalInOut(board.D17),  
    digitalio.DigitalInOut(board.D27),  
    digitalio.DigitalInOut(board.D22),  
    digitalio.DigitalInOut(board.D23),  
)
motor_2_coils = (
    digitalio.DigitalInOut(board.D5),   
    digitalio.DigitalInOut(board.D6),  
    digitalio.DigitalInOut(board.D13), 
    digitalio.DigitalInOut(board.D12), 
)
for coil in motor_1_coils + motor_2_coils:
    coil.direction = digitalio.Direction.OUTPUT

motor1 = stepper.StepperMotor(motor_1_coils[0], motor_1_coils[1], motor_1_coils[2], motor_1_coils[3], microsteps=None)
motor2 = stepper.StepperMotor(motor_2_coils[0], motor_2_coils[1], motor_2_coils[2], motor_2_coils[3], microsteps=None)

position = 0
target = FRONT
running = True

# thread
def motor_loop():
    global position
    while running:
        if position < target:
            motor1.onestep(style=stepper.DOUBLE)
            motor2.onestep(style=stepper.DOUBLE)
            position += 1
            time.sleep(CLEAR_DELAY if target == FRONT else BLUR_DELAY)
        elif position > target:
            motor1.onestep(direction=stepper.BACKWARD, style=stepper.DOUBLE)
            motor2.onestep(direction=stepper.BACKWARD, style=stepper.DOUBLE)
            position -= 1
            time.sleep(CLEAR_DELAY if target == FRONT else BLUR_DELAY)
        else:
            motor1.release()   # at target: coils off, the lead screw holds
            motor2.release()
            time.sleep(0.02)

# ---------- camera + detectors ----------
faces = cv2.CascadeClassifier('/usr/share/opencv4/haarcascades/haarcascade_frontalface_alt.xml')
eyes = cv2.CascadeClassifier('/usr/share/opencv4/haarcascades/haarcascade_eye_tree_eyeglasses.xml')

camera = Picamera2()
camera.configure(camera.create_preview_configuration(main={"size": (640, 480), "format": "RGB888"}))

try:
    # homing
    print("homing")
    for step in range(HOME_STEPS):
        motor1.onestep(direction=stepper.BACKWARD, style=stepper.DOUBLE)
        motor2.onestep(direction=stepper.BACKWARD, style=stepper.DOUBLE)
        time.sleep(0.005)
    position = 0

    # start the motor mechanism, drives to front  right away
    threading.Thread(target=motor_loop, daemon=True).start()

    # Camera loop: decides the target
    camera.start()
    state = "not looking"
    last_seen = 0
    print("running")

    while True:
        frame = camera.capture_array()
        gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

        for (x, y, w, h) in faces.detectMultiScale(gray, 1.3, 5):
            eye_list = eyes.detectMultiScale(gray[y:y+h, x:x+w], 1.3, 5)
            if len(eye_list) >= 2:
                last_seen = time.time()

        last_state = state
        state = "looking" if time.time() - last_seen < HOLD else "not looking"

        if state != last_state:
            print(state, "at", position)

        if state == "looking":
            target = BACK      # drift back: blurs
            led.value = True
        else:
            target = FRONT     # return to front: clear
            led.value = False

finally:
    # always runs, even after Ctrl+C or an error
    running = False
    time.sleep(0.05)
    camera.stop()
    motor1.release()
    motor2.release()
    led.value = False
    print("coils off")
```

![[Pasted image 20261210000353.png|467]]
How it will look when it's at the most clear state:
![[IMG_1369.jpeg|277]]

Both motors are working. The LED indicates the gaze detection: when gaze is detected, the LED lights up.
![[IMG_1363.mov]]

System with the right-side motor working. When it is first plugged in, the motor homes itself to the most blurred position and goes back to the clear position as no one is looking at it.
![[IMG_1379.mp4]]

I am pretty sad that I couldn't present the clock on time at the end of the semester, but hopefully I can make it function perfectly during winter break and have it ready to present at HSNY next semester:)



