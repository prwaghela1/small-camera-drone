# Small camera drone

A small quadcopter with a Wi-Fi camera, built from separate parts. It flew.

![The drone flying past trees and a building](images/flying.gif)

*The finished drone in flight.*

**Bachelor's third-year project, team of 4.** Terna Engineering College, University of Mumbai, 2023 to 2024.

## What I did

- Chose the frame and put it together.
- Mounted the four motors and wired them.

My teammates and I worked on the rest together.

<img src="images/frame.jpg" width="320" alt="The bare quadcopter frame, seen from above">

## Parts

| Motor | Flight controller | Battery | Camera |
| --- | --- | --- | --- |
| ![Motor](images/motor.jpg) | ![Flight controller board](images/flight-controller.jpg) | ![Battery](images/battery.jpg) | ![Wi-Fi camera module](images/camera.jpg) |
| 3.7 V brushed motor, 7 x 16 mm | Keeps the drone level by changing each motor's speed (PID control) | 3.7 V, 600 mAh | 1080p camera with a Wi-Fi module |

## How it flies

1. The controller reads the pilot's commands and the drone's tilt.
2. It compares the tilt it wants with the tilt it has.
3. It speeds up or slows down each motor to close the gap, many times a second.
4. The camera sends live video to a laptop over Wi-Fi.
