# 1. Introduction
Automated Guided Vehicle (AGV) technology provides significant advantages in carrier loading, finding widespread applications in warehouses, production lines, and distribution processes. The objective of this project is to develop a reliable and effective AGV surveillance system by addressing challenges encountered in the normal navigation routes of AGVs.
## 1.1. Purpose
The fundamental purpose of this project is to enhance safety in logistics and production processes by mitigating potential risks caused by deviations in the navigation routes of AGVs. Additionally, the developed surveillance system will enable more accurate prediction of AGV movements, facilitating rapid alarm notifications in the presence of abnormal situations. This is crucial for ensuring the safety of warehouse personnel and contributing to the seamless progression of production processes.

## 1.2. Scope
This project focuses on safety and efficiency issues in logistics and production processes where AGVs are utilized. The scope of the project includes the following areas:

* Safety of AGV Trajectories: 
Prevention of collision risks, chaotic situations, and disruptions in production processes arising from deviations in the normal routes of AGVs.
* Surveillance System Design: 
Design and implementation of an AGV surveillance system, incorporating forward and downward-facing cameras.

* Image Processing and Fusion Strategy: 
Calibration of coordinates between forward and downward-looking cameras, development of image processing, and fusion strategies.

# 2. General Description
***
## 2.1. Glossary
| Name | School ID |
| --- | --- |
| Actor | Entities utilizing the automatic parking system, including users, environmental sensors, other software and hardware components, Arduino, ROS, etc. | 
| Object Detection | The ability to recognize obstacles and lines in digital images, video feeds, and environmental sensor data. | 
| Computer Vision | The capability to analyze visual and environmental data to comprehend surroundings and recognize objects. | 
| YOLO Models | Deep learning algorithms used for object detection. | 
| C | A general-purpose programming language suitable for fulfilling low-level control and processing requirements in the project.| 
| C++ | A general-purpose programming language supporting object-oriented programming, applicable for complex algorithms in the project. | 
| ROS | Robot Operating System; an open-source software framework for developing and managing robotic applications. | 
| Arduino | A popular microcontroller board platform for embedded system projects. | 
***
## 2.2. Functional Requirements Overview: Autonomous Warehouse Vehicle Project
In the quest to develop a state-of-the-art autonomous warehouse vehicle, functional requirements were meticulously crafted to ensure efficient cargo handling, obstacle avoidance and autonomous parking. The project includes advanced features such as line recognition, cargo collection and transportation, obstacle detection, path planning and precise autonomous parking. Below is an overview of the functional requirements:

## 2.2.1. Line Tracking and Cargo Transportation:
### Line Recognition:
Computer vision techniques should be applied to accurately detect and follow designated lines in the warehouse environment.
### Cargo Receiving:
Autonomous capabilities will be developed for the vehicle to approach the cargo, recognize it, and safely remove it from a specific pickup point.
### Cargo Transportation:
Stability and safety during cargo transportation is ensured by using a combination of sensors and robust control algorithms.
## 2.3.2. Unblocking:
### Obstacle Detection:
We used a combination of computer vision and sensor-based systems to detect obstacles in the vehicle's path.
### Route Planning:
We applied dynamic path planning algorithms to enable the vehicle to navigate around obstacles and optimize the route to the destination.
### Emergency stop:
An emergency stop mechanism will be integrated to reduce possible collisions in unforeseen situations.
## 2.3.3. Autonomous Parking:
### Parking Zone Recognition:
Sensors and computer vision will be used to recognize designated parking zones within the warehouse.
### Precision Parking:
Precise autonomous parking techniques will be developed to ensure correct positioning of the vehicle in designated parking areas.
### Automatic Shutdown:
We will implement a system that will enable the vehicle to shut down autonomously after the parking process is successfully completed.
## 2.3.4. System Integration and Communication:
### Integration with Central System:
We will establish seamless integration with a central system to receive pick-up and drop-off instructions.
### Communication Protocols:
Implement reliable communication protocols for real-time data exchange between the vehicle and the central system.
## 2.3.5. Safety and security:
### Emergency Protocols:
Define protocols and mechanisms for handling emergencies, including safe cargo evacuation and systematic shutdown.
### Security precautions:
Implement security features to prevent unauthorized access and ensure the integrity and security of cargo during transportation.
## 2.3.6. User interface:
### Remote monitoring:
Provide a user-friendly interface for remote monitoring that allows users to track the vehicle's status, cargo, and location.
### Manual Override:
Flexibility and control will be provided by adding a manual override option for human intervention when necessary.
# 2.3. General Constraints and Assumptions: Autonomous Warehouse Vehicle Project
When defining the framework for an autonomous warehouse vehicle project, we consider various constraints and make certain assumptions that guide the development process.These constraints and assumptions serve as fundamental parameters, providing clarity and context for the  scope and implementation of the project.
## 2.4.1. Constraints
### 2.4.1.1. Hardware Realities: 
This project operates within the limits of  available hardware resources, including sensors, actuators, and computing capabilities.
### 2.4.1.2. Budget Realities: 
Financial constraints shape projects and require adherence to a given budget throughout development and deployment.
### 2.4.1.3. Compliance: 
Vehicle design and functionality must comply with existing safety and regulatory standards for autonomous systems in warehouse environments.
### 2.4.1.4. Temporal Pressures:
A predefined timeline dictates the project's pace, necessitating efficient development, testing, and deployment phases.
### 2.4.1.5. Operational Context:
Tailored for warehouse use, the autonomous vehicle's operation is constrained by the distinctive characteristics and layout of such environments.