# ROS1-TURTLEBOT-Waffle-Pi--Portfolio
A portfolio showcasing an autonomous TurtleBot3 robotics project using ROS, Python and YOLOv4, featuring person detection, autonomous navigation, object recognition, sensor fusion and SMACH-based behavioural control, demonstrated through physical robot experiments and RViz simulations.

# TurtleBot3 Autonomous Object Retrieval — Portfolio

## Project Overview

A robotics coursework project developed at King's College London in 2026, focusing on autonomous navigation, computer vision, robotic control and human-robot interaction.

The system integrates ROS, YOLOv4 and sensor data to detect people, autonomously approach them, recognise requested objects and execute an object retrieval workflow.

The project supports both physical TurtleBot3 hardware and simulated environments.

## Project Demonstration

### 1. Real-World Robot Demonstration

The physical TurtleBot3 rotates to search for a person, detects the target using YOLOv4, estimates their position using camera and LiDAR data, and autonomously approaches them while maintaining an appropriate stopping distance.

![Real-World Demonstration]<img width="800" height="450" alt="12142-1-ezgif com-video-to-gif-converter" src="https://github.com/user-attachments/assets/32897c0f-b0a0-4221-9df1-0ef9ca536ac2" />


### 2. Simulation and Object Recognition

The simulated environment is visualised using RViz.

The robot navigates towards a person, receives an object request through a ROS service, and uses YOLOv4 to identify the requested object.

The system coordinates navigation, object searching, recognition and retrieval through a SMACH state machine.

![Simulation Demonstration]<img width="480" height="853" alt="12144-1-ezgif com-video-to-gif-converter (1)" src="https://github.com/user-attachments/assets/46c26351-a8e0-4599-89e6-cb18c6717739" />




## Technical Implementation

### Computer Vision and Object Detection

- Integrated YOLOv4 and OpenCV for person and object recognition.
- Processed camera images and extracted bounding boxes, object categories and confidence scores.
- Implemented continuous image processing in a separate thread to support concurrent perception and movement.

### Sensor Fusion and Position Estimation

- Combined camera detections, LiDAR measurements and odometry to estimate the person's position.
- Used TF2 coordinate transformations to convert detected positions between reference frames.
- Compensated for object detection latency using timestamped odometry data.

### Autonomous Motion Control

- Implemented proportional control for linear and angular velocities.
- Published movement commands through the ROS `/cmd_vel` topic.
- Developed adaptive rotational search behaviour based on YOLO processing speed.
- Implemented automatic stopping, target confirmation and position correction.
- Configured the robot to stop between 0.5 and 1.0 metres from the detected person.

### Behavioural Control

Implemented a SMACH state machine to coordinate the following workflow:

1. Wait for a user's call.
2. Navigate to the designated room.
3. Detect and approach the person.
4. Receive an object request.
5. Search for and recognise the requested object.
6. Return to the recorded observation position.
7. Execute the collection service.
8. Return to the person and announce delivery.

### Object Memory

The system records previously recognised objects alongside the robot's position, orientation and observation timestamps.

This allows the robot to revisit known observation positions rather than repeatedly searching the entire environment.

### ROS Communication Architecture

- Topics for sensor data, observations and velocity commands.
- Services for object requests and detection results.
- Actions for autonomous navigation and person-approaching behaviour.
- SMACH for high-level task coordination.

## Technology Stack

- Python
- ROS 1
- TurtleBot3 Waffle Pi
- YOLOv4 / Darknet
- OpenCV
- LiDAR
- SMACH
- TF2
- RViz
- Catkin
- Linux

## Skills Demonstrated

- Robotics Software Development
- Autonomous Navigation
- Closed-Loop Motion Control
- Computer Vision
- Sensor Fusion
- Concurrent Programming
- Finite-State Machines
- Human-Robot Interaction

## Project Availability

This repository serves as a public portfolio showcasing the project's functionality and technical implementation.

The original coursework source code remains private to respect academic integrity.
