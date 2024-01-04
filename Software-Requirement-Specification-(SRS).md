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
| Name | Definition |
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
## 2.3.1. Constraints
### 2.3.1.1. Hardware Realities: 
This project operates within the limits of  available hardware resources, including sensors, actuators, and computing capabilities.
### 2.3.1.2. Budget Realities: 
Financial constraints shape projects and require adherence to a given budget throughout development and deployment.
### 2.3.1.3. Compliance: 
Vehicle design and functionality must comply with existing safety and regulatory standards for autonomous systems in warehouse environments.
### 2.3.1.4. Temporal Pressures:
A predefined timeline dictates the project's pace, necessitating efficient development, testing, and deployment phases.
### 2.3.1.5. Operational Context:
Tailored for warehouse use, the autonomous vehicle's operation is constrained by the distinctive characteristics and layout of such environments.
## 2.3.2. Assumptions:
### 2.3.2.1 Stable Illumination:
The project assumes a consistent and sufficient level of lighting within the warehouse for the effective operation of computer vision systems.
### 2.3.2.2 Obstacle Variety:
Both static and dynamic obstacles are assumed to exist within the warehouse, and the vehicle is designed to adapt to diverse scenarios.
### 2.3.2.3. Clearly Defined Markings:
Efficient line following presupposes the presence of distinct and discernible markings on the warehouse floor.
### 2.3.2.4. Charging Infrastructure:
The assumption is that a reliable charging infrastructure is in place within the warehouse to meet the autonomous vehicle's periodic charging needs.
### 2.3.2.5. Reliable Connectivity:
Stable and uninterrupted network connectivity is assumed to enable seamless real-time communication between the autonomous vehicle and the central control system.
### 2.3.2.6.Navigable Pathways:
The project assumes the availability of unobstructed and navigable pathways within the warehouse for smooth cargo pickup, transportation, and delivery.
### 2.3.2.7. Localized Operations:
Designed for localized operations, the autonomous vehicle is limited to the defined warehouse space and doesn't consider external navigation.
### 2.3.2.8. Predictable Cargo Handling:
The project assumes a structured cargo handling process, with predefined pickup and drop-off points to facilitate efficient and automated operations.
### 2.3.2.9. Emergency Response:
The assumption is that established emergency protocols are in place, ensuring that the autonomous vehicle operates within safety parameters in unforeseen events.
# 2.4. Specific Requirements: Autonomous Warehouse Vehicle Project
The precise demands for the self-governing warehouse vehicle initiative encompass an exhaustive array of functionalities, attributes, and capacities designed to facilitate effective management of goods, seamless maneuvering around obstacles, and self-directed parking within the confines of the warehouse environment.
## 2.4.1. Route Following and Cargo Management:
### 2.4.1.1. Path Recognition:
The automated vehicle is expected to employ sophisticated computer vision algorithms to accurately identify and adhere to designated pathways within the warehouse, ensuring precise navigation.
### 2.4.1.2. Cargo Retrieval:
A sophisticated mechanism is to be devised to empower the vehicle to independently approach predefined pickup locations, recognize cargo, and securely elevate it onto the vehicle.
### 2.4.1.3. Cargo Conveyance:
The system will integrate robust cargo handling mechanisms, leveraging sensors and control algorithms to ensure the steadfast transportation of cargo during the vehicle's traversal within the warehouse.
## 2.4.2. Obstacle Evading:
### 2.4.2.1 Obstacle Identification:
A comprehensive suite of sensors, including lidar and ultrasonic sensors, is mandated to be deployed for the detection of both stationary and dynamic obstacles obstructing the vehicle's route.
### 2.4.2.2 Pathway Planning:
Dynamic algorithms for path planning will be implemented to enable the vehicle to adeptly navigate around obstacles, optimizing routes for the seamless transportation of cargo.
### 2.4.2.3 Emergency Halting:
An integrated emergency halt system will be put in place, activated by the proximity of obstacles, ensuring immediate cessation to prevent collisions and uphold warehouse safety.
## 2.5.3. Self-Directed Parking:
### 2.5.3.1. Recognition of Parking Zones:
The vehicle is slated to utilize a blend of sensors and computer vision for the identification and localization of designated parking areas within the warehouse.
### 2.5.3.2. Precision Parking:
Cutting-edge algorithms will be formulated to facilitate meticulous self-directed parking, enabling the vehicle to position itself with precision within specified parking zones.
### 2.5.3.3. Automated Power Down:
Upon the successful completion of parking, an autonomous shutdown procedure is to be instituted, optimizing energy consumption and ensuring operational efficiency.
## 2.4.4. Integration with Central System and Communication:
### 2.4.4.1 Incorporation with the Central System:
The autonomous vehicle is required to seamlessly integrate with a central control system, facilitating efficient communication and coordination of tasks related to pickup, transportation, and delivery.
### 2.4.4.2 Real-time Data Exchange:
Implementing reliable and low-latency communication protocols is imperative to facilitate real-time data exchange between the autonomous vehicle and the central control system.
## 2.4.5. Safety and Security Measures:
### 2.4.5.1 Emergency Procedures:
A comprehensive set of emergency procedures will be articulated and implemented to guarantee the safety of both the vehicle and the warehouse environment in unforeseen or emergency scenarios.
### 2.4.5.2 Controlled Access:
The system is mandated to integrate robust access control measures, preventing unauthorized access to the vehicle's control systems and cargo, thereby ensuring the security of operations.
## 2.4.6. User Interface Design:
### 2.4.6.1. Remote Surveillance:
A user-friendly interface is to be devised for remote surveillance, empowering users to monitor the vehicle's status, oversee cargo, and receive real-time updates on operational parameters.
### 2.4.6.2. Manual Override Option:
The system is to incorporate an alternative for manual override, granting operators the capacity to assume control in situations necessitating manual intervention, thus ensuring adaptability and flexibility.
# 3. Use Case Scenarios for the Autonomous Warehouse Vehicle Project
## 3.1. Cargo Pickup and Delivery:
### Objective: The vehicle picks up cargo from a designated pickup point and securely delivers it to a specified drop-off point.
### Scenarios:
* The central control system initiates a cargo pickup request, specifying the pickup and delivery points.
* The vehicle autonomously navigates to the pickup point, adapting its speed to environmental variables such as traffic.
* Utilizing various sensors, the vehicle accurately identifies and picks up the cargo securely.
* During transit, the vehicle dynamically adjusts its route based on real-time environmental conditions.
* Upon reaching the delivery point, the vehicle safely unloads the cargo and completes the task.
## 3.2. Line Following:
### Objective: The vehicle accurately navigates by following designated lines within the warehouse.
### Scenarios:
* The vehicle starts its operation and initializes the line-following algorithm.
* Using line-following sensors and cameras, the vehicle continuously tracks and adjusts its position relative to designated lines.
* In cases of poor line quality, the vehicle employs image processing algorithms to enhance line detection and maintain precise navigation.
* The vehicle responds to sudden line deviations or changes, ensuring continuous and accurate line following.
## 3.3. Obstacle Avoidance:
### Objective: The vehicle navigates safely within the warehouse, avoiding both static and dynamic obstacles.
### Scenarios:
* The vehicle's sensors constantly scan the surroundings for obstacles, including both static structures and moving entities.
* Upon detecting an obstacle, the vehicle evaluates its position and motion to create a dynamic obstacle map.
* Using path planning algorithms, the vehicle devises an alternative route to circumvent obstacles efficiently.
* In critical situations where collision risk is high, the emergency stop system activates, bringing the vehicle to an immediate halt.
## 3.4. Autonomous Parking:
### Objective: The vehicle autonomously parks in designated areas within the warehouse.
### Scenarios:
* The vehicle identifies available parking zones using a combination of sensors and image processing techniques.
* Utilizing precise maneuvering algorithms, the vehicle navigates to the designated parking area.
* During the parking process, the vehicle continuously monitors its surroundings, adjusting its position for optimal parking.
* Upon successful parking, the system updates the vehicle's status, optimizing energy usage, and automatically shutting down.
## 3.5. System Integration and Communication:
### Objective: The vehicle seamlessly communicates and integrates with the central control system.
### Scenarios:
* The central control system issues real-time commands to the vehicle, such as initiating tasks or updating routes.
* The vehicle acknowledges received commands and provides constant updates on its status, location, and environmental conditions.
* In the event of communication disruption, the vehicle activates failsafe protocols, ensuring safe operation or stopping when necessary.
## 3.6. Safety and Security:
### Objective: The vehicle is prepared for any security threat and operates safely.
### Scenarios:
* The vehicle is equipped with a comprehensive set of security protocols to handle emergencies or unforeseen circumstances.
* If a system error or security vulnerability is detected, the vehicle enters a safe mode, ceasing autonomous operations.
* Emergency buttons or manual control options are available for operators to swiftly intervene in critical situations.
* Continuous surveillance of the vehicle's surroundings ensures prompt threat assessment and avoidance.

# 4. Conclusion
The development of the Autonomous Warehouse Vehicle Project has been guided by a comprehensive set of software requirements, encapsulating the diverse functionalities necessary for seamless cargo handling, obstacle navigation, and autonomous parking within a warehouse environment. The meticulous consideration of these requirements serves as the foundation for creating a robust and intelligent autonomous system.
## 4.1. Achievements
Throughout the specification process, the team has achieved a clear understanding of the project's scope, objectives, and critical functionalities. The definition of user roles, identification of system actors, and detailed requirements for object detection, computer vision, and motion planning lay the groundwork for the successful implementation of the autonomous vehicle.
## 4.2. Object Detection and Computer Vision
The integration of Object Detection, leveraging advanced computer vision techniques and YOLO models, empowers the vehicle to accurately identify objects, navigate designated paths using line recognition, and interact with its environment dynamically. The fusion of forward and downward-looking cameras, coupled with innovative QR code recognition through the downward camera, enhances the precision of pose estimation and ensures reliable navigation.
## 4.3. Motion Planning and Navigation
The autonomous vehicle's ability to navigate dynamically within the warehouse, avoiding obstacles and following marked paths, is a testament to the well-defined requirements in the realm of motion planning. The implementation of obstacle avoidance, path planning, and emergency stop protocols contributes to a robust navigation system that prioritizes safety and efficiency.
## 4.4. Autonomous Parking
The project's focus on autonomous parking is underscored by the development of precise parking algorithms, recognition of parking zones, and an automated shutdown procedure upon successful parking. These features not only optimize energy consumption but also enhance the vehicle's overall operational efficiency within the warehouse environment.
## 4.5. Future Considerations
While the current set of software requirements provides a solid foundation, continuous refinement and iteration will be essential to address emerging challenges and technological advancements. Future considerations may include the incorporation of additional sensors, optimization of image processing algorithms, and enhancements to the user interface for more intuitive control and monitoring.
## 4.6. Conclusion Statement
In conclusion, the Software Requirement Specification for the Autonomous Warehouse Vehicle Project serves as a comprehensive guide for the development team. The delineation of user characteristics, functional requirements, and system constraints ensures a systematic and well-informed approach to building an autonomous vehicle that excels in cargo handling, obstacle navigation, and parking within a warehouse setting.