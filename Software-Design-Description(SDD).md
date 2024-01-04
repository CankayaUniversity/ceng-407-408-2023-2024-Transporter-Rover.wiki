# 1. Introduction
## 1.1 Purpose
This document is created to elaborate on the software design of the Autonomous Warehouse Vehicle Project and define the software structures, algorithms, and components that will be used in the development stage of the project. The primary objective of our project is to optimize warehouse management processes and make material movement within the warehouse more efficient and reliable.
## 1.2 Project Description
The Autonomous Warehouse Vehicle Project aims to automate cargo transportation and placement processes in warehouse environments. The starting point of this project is to reduce manual handling operations in the warehouse, optimize warehouse management, and strategically redirect human resources to more strategic tasks. The vehicle should be able to follow specified lines, detect obstacles, and park safely in a designated storage area.
## 1.3 Objectives
The main objectives of our project are as follows:
* Line Following: The vehicle should be able to follow a specific line drawn on the floor, allowing it to move along designated routes within the warehouse.
* Obstacle Avoidance: The vehicle should be capable of detecting obstacles in its surroundings using sensors and navigate around them safely or choose an alternative route.
* Autonomous Parking: The vehicle should be able to park safely in a designated storage area. This process should be accomplished through precise sensors and algorithms.
* Safety and Efficiency: The software should adhere to safety standards while executing the vehicle's movements and tasks. Additionally, it should operate efficiently to maximize material movement within the warehouse.

***
## 1.4. Definitions
| Name | Definition |
| --- | --- |
| Autonomous Warehouse Vehicle | A vehicle that automates cargo transportation and placement tasks within a warehouse. | 
| Line Tracking | The process of detecting and following lines drawn on the floor to enable the vehicle to move along specific routes within the warehouse. | 
| Obstacle Avoidance | The capability of the vehicle to detect obstacles within the warehouse using sensors and avoid them safely. | 
| Autonomous Parking | The ability of the vehicle to park safely in a designated storage area. This process is accomplished through precise sensors and algorithms. | 
| Computer Vision | A subfield of Artificial Intelligence focused on recognizing and understanding objects using visual inputs.| 
| YOLO Models | YOLO (You Only Look Once) Models are a family of object detection algorithms used in real-time computer vision applications. | 
| Sensors | Hardware components on the vehicle used to collect environmental data for line tracking, obstacle avoidance, and autonomous parking processes. | 
| Control Algorithms | Software algorithms that guide the vehicle's movements and coordinate tasks. |
| Database | An organized collection of structured data storing user settings, camera configurations, and statistical data for local processing in Insightio. | 
| UI (User Interface) | The graphical or text-based interface facilitating interaction between the user and the application. | 
| C and C++ | General-purpose programming languages used for various applications, ranging from low-level operations to high-level applications. | 
| Arduino | An electronic platform and programming language used for embedded systems and prototyping. | 
| Jetson Nano | An embedded system and artificial intelligence computing platform produced by NVIDIA. Designed for high-performance computing and deep learning applications. | 
***
# 2. System Overview
## 2.1 Project Objectives
The Autonomous Warehouse Vehicle Project encompasses an automation system designed to perform cargo transportation and placement tasks within a warehouse. 
The primary objectives are as follows:
* Achieving autonomous pickup and delivery of cargo.
* Integrating line tracking, obstacle avoidance, and autonomous parking capabilities.
* Enhancing material movement within the warehouse to optimize operational efficiency.
## 2.2 System Architecture
The autonomous warehouse vehicle includes a set of integrated systems and components. 
The key components are as follows:
* Line Tracking Module: Detects lines drawn on the floor to enable the vehicle to move along specific routes.
* Obstacle Detection Module: Utilizes sensors to detect obstacles around the vehicle and develops strategies to safely avoid these obstacles.
* Autonomous Parking Module: Employs algorithms and precision sensors to park the vehicle safely in a designated storage area.
* Control Algorithms: Software algorithms coordinating various tasks and directing the vehicle's movements.
## 2.3 Software and Programming Languages
The project will utilize C and C++ programming languages, offering features suitable for general-purpose programming and embedded systems. Additionally, the Arduino and Jetson Nano platforms will be integrated into the project.
## 2.4 External Libraries and Frameworks
External libraries such as OpenCV for line tracking and object detection and frameworks like YOLO (You Only Look Once) will be used in the project.
## 2.5 System Integration
The integration of the autonomous warehouse vehicle system involves the interaction of various components and modules. Line tracking, obstacle avoidance, and autonomous parking modules are integrated by control algorithms, and an interface is provided.
## 2.6 Algorithms
### 2.6.1. Obstacle Detection and Avoidance Algorithm:
![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Transporter-Rover/blob/main/wiki_images/ka%C3%A7%C4%B1%C5%9F%201.jpg)

Algorithms are used to calculate the shortest possible route by considering the surroundings and the distribution obtained from the ultrasonic sensor.
* At the starting point, the algorithm places a starting marker.
* The algorithm continuously analyzes the surroundings and the distribution obtained from the ultrasonic sensor.
* Based on the information about the surroundings and the distribution obtained from the ultrasonic sensor, the algorithm calculates the nearest safe route.
* To follow the safe route, the algorithm sends instructions to the vehicle's control panel.
* The vehicle follows these instructions and tracks the designated route.
* The algorithm continues to calculate and send instructions to the control panel to target the shortest route.
An important part of the algorithm is to stop the vehicle when it reaches a distribution of less than approximately 30 centimeters. In this case, an alert directive is sent to stop the vehicle and activate the warning system. If this situation persists for 15 seconds or less, the alert system remains active.

***
![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Transporter-Rover/blob/main/wiki_images/ka%C3%A7%C4%B1%C5%9F%202.jpg)

***
### 2.6.2. Navigation Algorithm
![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Transporter-Rover/blob/main/wiki_images/navigasyon%201.jpg)
![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Transporter-Rover/blob/main/wiki_images/navigasyon%202.jpg)
### 2.6.3. Mobility Algorithm
![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Transporter-Rover/blob/main/wiki_images/hareketlilik1.jpg)
![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Transporter-Rover/blob/main/wiki_images/harektlili%202.jpg)