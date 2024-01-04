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