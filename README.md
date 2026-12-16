# CK-01: CKC's First_Ai-driven_Robot
An AI driven mobile robot being developed as a robotics class project.

It will use a Raspberry Pi 4 as its main computer and will be designed to communicate with people, see its surroundings, move on wheels, avoid obstacles, and show expressive animated eyes on a 7 inch display.

## Planned Features

- AI powered conversation using an API
- Voice input through a microphone
- Spoken responses through a speaker
- Camera based vision
- Real time obstacle detection
- Mobile movement using wheels
- Encoder based motor feedback
- 7 inch display with animated eyes
- 360 degree LiDAR based navigation
- ToF based close range obstacle detection
- Emergency stop system

## Planned Hardware

- Raspberry Pi 4, 4 GB
- Raspberry Pi Camera Module
- USB webcam
- ESP32 microcontroller
- Four JGA25 geared DC motors with encoders
- Dual channel motor driver
- 7 inch HDMI display
- LD06 360 degree LiDAR
- VL53L7CX 8×8 ToF sensor
- USB microphone
- USB speaker
- Rechargeable battery pack
- DC DC voltage converters
- Custom three level chassis
- Wheels, motor mounts, screws, standoffs, wires, and connectors

## Software Plan

The project software will include:

- Raspberry Pi operating system setup
- Python robot control software
- ESP32 motor controller firmware
- Motor encoder reading
- Camera capture and computer vision
- Speech recognition
- Text to speech
- API based AI communication
- Animated display expressions
- Obstacle avoidance
- LiDAR based navigation
- Safety and emergency stop controls

## Project Structure

```text
ai-mobile-robot/
├── README.md
├── docs/
│   ├── wiring/
│   ├── hardware/
│   └── project-notes/
├── raspberry_pi/
│   ├── ai/
│   ├── camera/
│   ├── display/
│   ├── speech/
│   ├── sensors/
│   └── main.py
├── esp32/
│   ├── motor_controller/
│   └── encoder_reader/
├── hardware/
│   ├── wiring-diagrams/
│   └── CAD-files/
└── tests/
```

## Team

This project is being developed by the Robotics students of Class 9th B and C of CKC,JHS.

Team members, responsibilities, and contributions will be recorded in the project documentation.

## Safety

The robot will be tested at low speed and in a controlled area. An emergency stop will be included so that motor power can be disconnected quickly.

API keys and other private credentials must never be uploaded to GitHub. They must be stored in local environment files that are excluded using `.gitignore`.

## Project Status

Current status: Planning and component selection.

Future milestones:

1. Create the GitHub repository - done
2. Finalize the component list - done
3. Build the chassis
4. Test the motors
5. Set up the Raspberry Pi
6. Connect the display, camera, microphone, and speaker
7. Program the ESP32 motor controller
8. Add AI communication
9. Add sensors and navigation
10. Test and demonstrate the complete robot
```
