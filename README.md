
# TurtleBot3 Autonomous Object Retrieval — Portfolio

## Project Overview

A robotics coursework project developed at King's College London in 2026, focusing on autonomous navigation, computer vision, robotic control and human-robot interaction.

The system integrates ROS and YOLOv4 to detect and approach people, recognise requested objects and execute an autonomous object retrieval workflow.

## Project Demonstration

### 1. Real-World Robot Demonstration

The TurtleBot3 rotates to search for a person, estimates their position using camera and LiDAR data, and autonomously approaches them using closed-loop motion control.

<img width="800" height="450" alt="Real-World Robot Demonstration" src="https://github.com/user-attachments/assets/32897c0f-b0a0-4221-9df1-0ef9ca536ac2" />

### 2. Simulation and Object Recognition

The robot detects and approaches a person, receives an object request and uses YOLOv4 to recognise the requested object. The simulation is visualised using RViz.

<img width="480" height="853" alt="Simulation Demonstration" src="https://github.com/user-attachments/assets/46c26351-a8e0-4599-89e6-cb18c6717739" />

## Technical Implementation

### Computer Vision

- Integrated YOLOv4 and OpenCV for person and object recognition.
- Implemented concurrent image processing and robot movement using multithreading.

### Position Estimation and Motion Control

- Combined visual detections, sensor data and odometry to estimate target positions.
- Compensated for object detection latency using timestamped odometry data.
- Implemented proportional control to regulate linear and angular velocities based on distance and heading errors.

### Behavioural Control

Implemented a finite state machine (FSM) using SMACH to coordinate the robot's autonomous behaviour:

1. Receive a user call, navigate and approach the person.
2. Receive an object request and search for the requested object.
3. Recognise the object and execute the collection service.
4. Return to the person and announce delivery.

### Object Memory

Implemented an object memory mechanism that records previous object observations and their corresponding robot positions, allowing the robot to revisit known observation locations without repeating unnecessary searches.

### ROS Communication

Used ROS topics, services and actions to coordinate perception, navigation and behavioural control.

## Technology Stack

- Python
- Linux
- ROS 1
- YOLOv4
- OpenCV
- SMACH
- RViz

## Project Availability

This repository serves as a public portfolio showcasing the project's functionality and technical implementation.

The original coursework source code remains private to respect academic integrity.
