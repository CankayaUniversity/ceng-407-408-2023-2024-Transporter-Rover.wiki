### Transporter Rover (AGV CAR) Literature Review
> Department of Computer, Mechanical and Mechatronics Engineering, University of Cankaya
***
### Team Members
| Name | School ID | Department |
| --- | --- |---|
| `Barış Berker BAYRAM` | 201811012 | CENG |
| `Ahmet Selim` | 201817030 | MECE |
| `Burçak DOĞAN` | 201815020 | ME |
| `Mustafa Furkan EROĞLU` | 201817252 | MECE |
***
### Abstract
Used to transport bulky and heavy items in the warehouse. We started this project to increase such 
Industry 4.0 examples and produce such products in our country. To ensure the safe operation of 
AGV, this article introduces a visual surveillance system by taking full advantage of it. Measurements 
from forward and downward cameras. Especially the AGV we will use in the front camera estimates 
their position and attitudes by following landmarks in the detected environment. advanced image 
sequences. It also allows us to use the mapping created by the tool with the ROS software. Also, 
downward camera. It is used to detect QR codes fixed to the ground. The AGV poses in the absolute 
reference frame. The QR we detect leads to the most accurate result with the virtual shipping area 
we create ROS software and image processing

![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Transporter-Rover/blob/main/wiki_images/Screenshot_2.png)

### What is the Transporter rover?
In the dynamic realm of autonomous warehouse robotics, our innovative project stands as a
beacon of technological advancement, seamlessly integrating cutting-edge functionalities to redefine
the intricacies of logistics operations. Our autonomous warehouse robot is not merely a machine but a
transformative solution designed to navigate the complexities of the warehouse environment, locate
products, and orchestrate their efficient delivery to predetermined destinations. This embodiment of
advanced technology and operational precision sets a new standard for warehouse management.
At the heart of our autonomous warehouse robot lies a sophisticated line-following mechanism,
meticulously engineered to trace predefined paths with unparalleled precision. This mechanism not
only ensures the seamless pickup of products but also orchestrates their transportation with a
choreographed finesse to designated delivery points. The synergy between technology and operational
efficiency is the cornerstone of our project, reshaping the landscape of warehouse management. Upon
the successful completion of a delivery mission, our autonomous warehouse robot engages in a
strategic decision-making process. Dynamically calculating the nearest charging and parking points
based on its current location, the robot showcases adaptability through advanced algorithms. The
subsequent journey to these calculated points is guided by a state-of-the-art line tracking management
system, allowing the robot to navigate effortlessly, even in the face of dynamic obstacles. The
adaptability of our robot is further underscored in its response to obstacles, whether they are fixed
structures or dynamic entities. In such scenarios, the robot exhibits a sophisticated level of agility,
executing strategic maneuvers or temporarily halting until the obstruction is cleared. This proactive
approach not only ensures the safety of transported goods but also contributes to the overall safety
and efficiency of the warehouse environment. As our autonomous warehouse robot reaches the
parking point, another layer of intelligent decision-making unfolds. Employing advanced image
processing, the robot calculates the most suitable parking location, optimizing spatial utilization within
the warehouse. This fusion of technology and efficiency ensures a seamless orchestration of operations,
enhancing the overall warehouse management ecosystem. A distinctive feature of our project involves
envisioning the robot entering a waiting state, strategically positioned between two objects or vehicles.
This intentional pause is not just a functional aspect but a strategic operational decision. It facilitates
the fluid flow of goods within the warehouse, contributing to an organized and efficient task flow that
aligns with the dynamic nature of modern logistics. In summary, our autonomous warehouse robot
project transcends the conventional boundaries of logistics, ushering in a new era of efficiency and
precision. The amalgamation of advanced line-following mechanisms, intelligent decision-making
processes, and adaptive responses to obstacles positions our robot as a transformative force, redefining
the narrative of autonomous logistics in warehouse management.

### I. INTRODUCTION;
Automated guided vehicle (AGV), It provides benefits in carrier loading. It is possible to travel along 
the road. In warehouses [1], [2]. General scenarios of AGV Includes transportation of raw materials, 
semi-finished products production lines, storage, and collection operations storage and distribution 
[3], [4]. In normal AGV path, AGV may deviate gradually. Deviation from the expected path due to 
cyber-attacks, wireless command blocks, and untimely adjustments are a few of them [5]. This 
deviation can cause collisions between AGVs and cargoes, the chaos of transportation, the entire 
production process and even disaster losses of warehouse personnel [6]. Thus, it is necessary to build 
an AGV surveillance system to estimate the AGV trajectories online and issue an alarm in the 
presence of path deviations. Generally, the AGV surveillance methods could be classified into vision 
based, laser based, magnetic based, wire based, color tape-based methods [6]. Among the 
surveillance methods, computer vision is a promising category because of its impressive advantages 
in costs, small size, abundant information, and computational efficiency [6]. For the sake of this, the 
vision-based surveillance system has been widely explored in both the academic and industrial fields. 
However, the vision system has the limitation of the inherent disadvantages regarding its long-term 
drift & considerable computational costs, landmark tracking failures in the context of the texture less 
environments, scale ambiguities [7]. These problems have impaired its potential applicability’s in the 
AGV surveillance scenarios. To solve these problems, this works makes full sue of the downwardlooking camera to compensate for the forwardlooking camera drawbacks. The downward camera 
captures the QR codes posted on the floor and estimates the absolute poses with reference to the 
global warehouse frame. Because the downward-looking visual surveillance has the relatively higher 
accuracy, it could remarkably reduce the accumulated forward-looking camera estimation drifts and 
make up for the errors of the estimated AGV poses over the adjacent QR code distances. Despite the 
advantages of the downward-looking and forward-looking visual surveillance, the fusion still has 
several issues that need to be solved for AGV surveillance. Firstly, the forward-looking and 
downward-looking cameras are supposed to be rigidly fixed and precisely calibrated before fusion. 
Yet the traditional calibrations are unable to find the appropriate visible views [8]. In addition, the 
solution of minimizing the downward and forward-looking visual residuals may get stuck in the local 
minimum or even cause system failures due to the inappropriate fusion strategy. To address these 
issues, this paper designs an innovative forward-downward visual fusion strategy. Firstly, the 
coordinates between the downward-looking camera and forward-looking camera are calibrated 
using the SE3 model. The transformation between the multi-view references is estimated by aligning 
the trajectories in a consistent manner. Secondly, the AGV positions and orientations are jointly 
estimated by the visual-QR measurements. Lastly, the map points and keyframes are jointly 
optimized in the modified graph optimization framework. The contributions of this paper are 
summarized as follows.

![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Transporter-Rover/blob/main/wiki_images/Screenshot_1.png)

Automation of storage facility and management has made a new generation of industries that 
primarily focusses on automated goods transportation in storage facilities, live shipment tracking, 
automated dispatch, and merchant resource management. 
A Warehouse management system must satisfy the following: 
• To decrease the time of storage retrieval inside very large storage facilities. 
• To minimize the storage space to accommodate more goods in smallest possible storage area 
[9],[10]. 
• To decrease the time to take a product from placing order by a consumer to delivery of the order to 
consumer. 
• To increase the sales and operations capability of a storage facility [11]. 
• To observe the current trading environment and to pull insights of the consumer behavior there by 
increasing sales and generating profits. 
• To perfectly synchronize IT infrastructure and real time data analytics.
To continuously operate the storage facility and handle huge loads of goods and products, shifting to 
an automated robotic solution increases the chance of faster manipulation and transport of goods, 
faster dispatching, and faster processing time [12],[13]. To increase the capacity of a warehouse to 
withhold a huge stock either the area of the warehouse needs to be enormous, or stocks must be 
piled up on one another. This results in low space for human controlled vehicles inside the 
warehouse to move the stock to one place to another which sometimes leads to congestion and jams 
there by clogging up entire orders and halting the dispatch process. This problem can be efficiently 
solved by automated robotic warehouse transport bots which are controlled by sophisticated 
algorithms and technologies like data acquisition, software synchronization, job scheduling, real time 
updates and inter robot communication and positioning systems that periodically adapt to the 
warehouse operation procedure and can be changed and modified by humans when needed [14].
### II. RELATED WORKS;
Proposed high-performance autonomous Inventory MAV for operation in warehouses. BLUE 
Navigates warehouse aisles and detects placed stock on shelves with a multi-mode sensor 
installation including one RFID reader and two high-resolution cameras. [15] Proposed a method for 
extracting deviation of AGV navigation path based on chromaticity threshold segmentation. This 
method adopts the idea of pre-closed-loop control, realizing AGV’s path automatic tracking, key 
point turning, automatic driving, and recognition of the navigation line laid on the ground through 
the path tracking controller. However, in factories or workshops with a single scene, there exist 
problems such as significant changes in lighting and excessive brightness or darkness, which result in
issues with setting the chromaticity threshold and consequently lead to the failure of AGV’s 
navigation system and erroneous path planning.[16] proposed a Spatial Convolutional Neural 
Network (SCANN) to detect lanes by replacing layer-to-layer convolution in traditional feature maps 
with spatial slice-to-slice convolution, thereby transmitting information between rows and columns 
of pixels. However, the overall time complexity increases and real-time performance decreases, 
making it difficult to quickly identify whether there are anomalies in the AGV’s driving process. [17]
Proposed an efficient lane detection algorithm based on iterative search and Ransac curve fitting, 
which improves the robustness of the vehicle navigation system. However, in environments where 
the color characteristics between the lane and the background are not distinct, such as AGV 
workshops or factories, the reliability of AGV navigation is reduced. [18] Using visual detection 
technology to detect the motion status (position, attitude, velocity) of AGV can quickly identify 
whether the AGV system has anomalies. Existing detection methods are mostly based on the firstperson view, which results in long-term error accumulation and does not consider the impact of 
occlusion and lighting changes in factory environments on detection, leading to low detection 
accuracy. At the same time, the downward-facing camera has a limited field of view and can only 
capture a limited range of images, resulting in distortion in capturing image details.
### III. SYSTEM MODEL;
This paper designs the AGV surveillance system by fusing the forward-looking and downward-looking 
visual measurements. The downward camera detects the QR codes pasted on the AGV running 
paths. The 2D positions and orientations relative to the global frame of the digital workshop could be 
estimated. Besides, the forward-looking images are also exploited to estimate the AGV poses in the 
optimization framework. Our method firstly performs the initialization on the parameters: the frame 
transformation matrix TCF CD between the forward-looking camera frame (short as CF frame) and 
downward-looking camera frame (short as CD frame), and the initial 3D points pw 1, pw 2, ···, pw M 
using the Maximum-A Posteriori alignment strategy. After the initialization, the AGV surveillance will 
be split into tracking thread and local mapping thread. The tracking thread will yield the initial AGV 
poses and the captured 3D points. The local mapping thread will update these estimates in the graph 
optimization manner. It should be noted that the downward camera captures the QR info and 
estimate the AGV positions more accurately, but the QR codes are merely available intermittently 
(i.e., there is a certain distance between the adjacent QR codes). Comparably, the forward-looking 
visual sensor could constantly collect the forward image sequences while the AGV is running, though 
the presence of long-term drifts.
Figure 3 shows a material handling system for an indoor factory considered in this paper with a 
square area of D^area[m] on one side having multiple obstacles (such as walls, shelves, pillars, etc.). 
The communication system consists of a single BS multiple AGVs, which are indexed by i, where i ∈ I 
and I = {1, 2, . . . , I}. BS and multiple obstacles are fixed and placed as shown in Fig. 3. The twodimensional location of BS is expressed by u^bs = [x^bs [m], y^bs [m]] ^⊤ and the height of BS 
antenna is denoted by H^bs [m]. The two-dimensional locations of multiple obstacles are 
represented by a set U^obs. Each AGV travels to its allocated destination to transport materials and 
goods during a simulation time T^sim [sec]. The two-dimensional location of AGV i at time t, where t 
∈ [0, T^sim], is represented by ui(t) and the antenna height of AGV i is denoted by Hi [m]. This paper 
assumes AGV i follow the motion equation given as follows [19]:

![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Transporter-Rover/blob/main/wiki_images/Screenshot_3.png)

where vi(t) [m/sec], ωi(t) [rad/sec], θi(t) [rad] are the linear and angular velocities and the heading 
direction of AGV i at time t. Furthermore, the velocity and acceleration are constrained as follows:

![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Transporter-Rover/blob/main/wiki_images/Screenshot_4.png)

where V [m/sec], Ω[rad/sec], Av [m/sec2], Aω [rad/sec2] are maximum velocities and accelerations. 
This paper assumes that each AGV communicates with BS, i.e., transmits sensing information and 
images as it travels to its destination for material∆ handling.
### IV. DOWNWARD CAMERA POSE ESTIMATION;
In the warehouse, the array of QR codes is pasted regularly on the ground. Every QR code has a label 
ID that is consistent to the global coordinate in the warehouse. If the downward camera scans the 
QR code, the corresponding QR ID qri and the linear displacements on X-Y axes & the angular 
displacement, i.e., {∆x, ∆y, ∆φ} will be computed. In this paper, it is assumed that the AGV is moving 
on the planar ground. In other words, the AGV moves in the 3-DOF fashion, i.e., translations on X-Y 
plane and rotations along the Z-axis. Given the i − th QR label qri, the corresponding QR code 
coordinates (with reference to the building coordinate system) could also be derived, denoted by 
{xqri, yqri , zqri }. Together with the relative displacements {∆x, ∆y, ∆φ} CD, the downward camera 
positions {xCD, yCD , zCD } Win the world frame could be computed.

![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Transporter-Rover/blob/main/wiki_images/Screenshot_5.png)

Afterwards, the AGV body positions {xB, yB, zB}^W in the world frame could also be derived as 
follows.

![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Transporter-Rover/blob/main/wiki_images/Screenshot_6.png)

### Design of an AGV system
In this section of the report, it is concluded that the dimensions of the design should have a length of 420 mm, a width of 317 mm and a height of 220 mm as a result of the scanning and examination of the data results during the design of the automatic guided vehicle. The load capacity calculated so far and expected to lift is 5kg and it is agreed that it should be capable of lifting a load up to 60 mm into the air. It was decided that the vehicle should have two large and three small (drunk wheels).

### VI.Frame Design
Hellenak's kame was designed with the use of parametric technology. Parametric modeling resulted in alternate draws and rendered views and gave flexibility in designing various aspects of the vehicle. Extensive stress analysis gave the fmal form of the chassis, which is shown in Figure IV. [20]

![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Transporter-Rover/blob/main/wiki_images/Screenshot_7.png)

This design approach increases the strength of the system and as a result the system can lift more weight. A static analysis is conducted, in order to validate the strength of the aluminum structure. Specifically, the model of the structure is tested, in different loads, in order to estimate the limits of the design. Our main concern is to fmd out if the yield limit of the material used is exceeded and plastic deformations are developed. For the estimation of the stresses developed, the ANSYS specialized Finite Element Analysis @EA) program is used. Finite Element Analysis is used more and more in the development of new products, providing the manufacturers low cost redesign and optimization times. [21] 

![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Transporter-Rover/blob/main/wiki_images/Screenshot_8.png)
### VII.Motor Selection
Motors The motor of AGV generally is mounted with an encoder in order to measure the distance of path. The motor type which are used in AGV are named as Geared DC motor, brushless DC motor, servo motor. these motors are selected based on their impacts on flexibility and accuracy of AGV movement. Drive mode is divided into single wheel drive, differential drive and omnidirectional drive. Single wheel drive means a driving wheel have the function of walking and steering and two driven wheels are fixed. Differential drive has two drive wheels that use the speed difference to realize rotation. Omnidirectional drive is much more flexible. With two driving and rotatable wheels, both parallel movement and differential drive function are available [22].
###  VIII.LOAD TRANSFER METHODOLOGY 
Unit load AGV has many kinds of decks (e.g. lift, roller, chain, etc) to transport materials. In the consideration of the transfer requirements of automobile assembly production lines, we suggest a material transport control methodology to locate AGV beside the load stand accurately and retrieve and deposit the pallet automatically. [23].
### IX.LOAD-TRANSFER MECHANISM DESIGN 
In order to execute the retrieving and depositing behaviors required in the long-travel materials transport process, a bothside three-level push-pull load-transfer mechanism is designed. This mechanism contains a lifting module and a translational module, as shown in Fig.VIII[23].

![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Transporter-Rover/blob/main/wiki_images/Screenshot_9.png)

### X.MANUFACTURING PROCESS 
The manufacturing process of the vehicle involves five distinct components. The initial phase focuses on crafting the outer shell, employing sheet metal plates for the exoskeleton. These plates are meticulously cut to the required size and shaped using a bending method. Subsequently, the shaped pieces are welded together, resulting in the completion of the exoskeleton. Moving on to the second aspect, the vehicle skeleton incorporates aluminum sigma profiles. These profiles are cut to specified dimensions and interconnected using apparatus, forming the essential framework. The third component encompasses the production of in-wheel motors and passive wheels responsible for mobility, designed in accordance with the Digital Twin specifications and fortified with epoxy, hydrophobic spray, and tubing for sealing. The fourth facet pertains to the carrier system, constructed from iron profiles and sheet metal plates. The iron profiles are cut, melted together, and welded, while the sheet metal undergoes cutting, bending, and welding processes before the two sections are merged. Finally, the fifth part involves the creation of the lift system and the conveyor belt system. The lift system incorporates iron profiles and sheet metal plates, fused through welding, while the conveyor belt system integrates iron profiles, pulleys, belts, and bearings, providing efficient movement facilitated by the fusion-welded pulleys and strategically placed bearings. This comprehensive process ensures the meticulous fabrication of each integral component, culminating in the production of a fully functional vehicle. [25]
System Configuration
 The configuration of the vehicle forces is shown in figure IV. It is seen that the two sprockets in the middle of the AGV are driving wheels, which are actuated separately by two DC motors. So there are two trajectories of line and arc for this kind of AGV. The center of linking line between two driving wheels is the kinematics origin of AGV. [26] Design and Development of an Automated Guided Vehicle for Educational Purposes, Khosro Bijanrostami Submitted to the Institute of Graduate Studies and Research in partial fulfillment of the requirements for the Degree of Master of Science in Mechanical Engineering Eastern Mediterranean University September 2011 Gazimağusa, North Cyprus

![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Transporter-Rover/blob/main/wiki_images/Screenshot_9.png)

Plated through-holes, commonly known as vias, are holes that facilitate connections between the layers of a circuit board, allowing the transmission of electric current. Leaded circuit components mounted on the board are inserted into these holes, serving as pathways for interlayer transmission. In surface mount technology, there are copper or solder-coated pads on which the components rest, providing a flat surface. Some conductive copper regions are interconnected by waterways, which conduct electric current. Thicker waterways are used for higher currents, while thinner ones suffice for lower currents.

Printed Circuit Board (PCB) design is typically done using computer programs. Well-known PCB design software includes OrCad, Proteus (ISIS and ARES), Protel, and PCAD. Considerations in PCB design include trace spacing, via widths, placement of bypass capacitors, positioning of radio frequency-emitting components to minimize interference with integrated circuit elements, isolation using a Faraday cage if needed, and the separation of digital and analog ground planes.

Materials like copper-clad laminates, where copper is bonded to materials such as fiberglass, are known as copper-clad FR4. The circuit schematic is transferred onto this material in the form of a thin film. Using a resistive ink or similar substance, conductive paths are drawn on the board, outlining the desired circuitry. The board is then exposed to a specialized acid mixture that selectively removes exposed copper, leaving behind the protected traces. After washing off the remaining ink layer, the circuit board is ready for use.
***
V= linear AGV velocity (mm/s)  = angular AGV velocity (rad/s) W = distance between two sprockets = 400mm Vr = velocity of right wheel (mm/s) Vl = velocity of left wheel (mm/s) 

### Electrical and Electronic Design of AGV system
Circuit boards (BDK for short, PCB[IX]) are plates made of separated insulating materials containing conductive (conductors are copper) paths and islands to mount electronic circuit elements and soldered inside sections between the surfaces.

![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Transporter-Rover/blob/main/wiki_images/WhatsApp%20G%C3%B6rsel%202024-01-04%20saat%2001.13.55_d408d743.jpg)

Plated through-holes, commonly known as vias, are holes that facilitate connections between the layers of a circuit board, allowing the transmission of electric current. Leaded circuit components mounted on the board are inserted into these holes, serving as pathways for interlayer transmission. In surface mount technology, there are copper or solder-coated pads on which the components rest, providing a flat surface. Some conductive copper regions are interconnected by waterways, which conduct electric current. Thicker waterways are used for higher currents, while thinner ones suffice for lower currents.

Printed Circuit Board (PCB) design is typically done using computer programs. Well-known PCB design software includes OrCad, Proteus (ISIS and ARES), Protel, and PCAD. Considerations in PCB design include trace spacing, via widths, placement of bypass capacitors, positioning of radio frequency-emitting components to minimize interference with integrated circuit elements, isolation using a Faraday cage if needed, and the separation of digital and analog ground planes.

Materials like copper-clad laminates, where copper is bonded to materials such as fiberglass, are known as copper-clad FR4. The circuit schematic is transferred onto this material in the form of a thin film. Using a resistive ink or similar substance, conductive paths are drawn on the board, outlining the desired circuitry. The board is then exposed to a specialized acid mixture that selectively removes exposed copper, leaving behind the protected traces. After washing off the remaining ink layer, the circuit board is ready for use.

### xI.POWER ELECTRONICS DEFINITION

Power electronics is a branch of science that primarily focuses on controlling the energy supplied to a load and transforming different forms of energy. It is a highly attractive and significant discipline within Electrical Engineering. Power electronics requires a fundamental understanding of Mathematics, Circuit Theory, and Electronic principles.

Power electronics is one of the most crucial branches in the rapidly expanding electronic sector.
Initially confined to industrial applications, power electronics circuits and devices have now extended beyond industry boundaries, entering households, offices, and vehicles in today's world.

![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Transporter-Rover/blob/main/wiki_images/temelyap%C4%B1.jpg)
### POWER ELECTRONICS: APPLICATIONS AND INDUSTRIAL USAGE

### POWER ELECTRONICS SYSTEM:

The fundamental structure of a power electronics system is illustrated in block form.
As depicted in the figure, a power system consists of two main sections: the power circuit and the control circuit.

### ## APPLICATION AREAS OF POWER ELECTRONICS:

## In Industry:

* In energy transmission and distribution.
* For motor control in various applications.
* Automation of machinery.
* Heating and cooling processes.
* In production and assembly industries.
* Power supply and control systems of various types.

## In Buildings, Offices, and Homes:

* Building automation systems.
* In heating, cooling, ventilation, and security systems.
* All office equipment.
* Entertainment, sports, and gaming devices.
* Medical devices.
* Home appliances such as washing machines, dishwashers, refrigerators, air conditioners, vacuum cleaners, etc.

**## In Transportation Vehicles:**

* Power systems in aircraft and other air vehicles.
* In railway and metro vehicles and ground systems.
* Electronic systems in heavy vehicles like buses, trucks, and tractors.
* Electrical power and control systems in automobiles.
* In vehicles such as forklifts, mobile cranes, concrete mixers, etc.

## In Agriculture and Livestock:

* Automation and control in greenhouse systems.
* Open-field irrigation and product control systems.
* Automation of agricultural machinery.
* Maintenance and automation in animal farming facilities such as poultry farms and barns.
* Control of field and land cultivation, planting, and fertilization processes.
* Applications in seed cultivation and seedling growth studies.
### INDUSTRIAL APPLICATIONS OF POWER ELECTRONICS:
The fundamental static and dynamic industrial applications of power electronics, along with other important industrial application areas, are outlined below.

## Basic Static Applications:

* Uninterruptible Power Supplies (UPS).
* Switched-Mode Power Supplies (SMPS).
* Resonant Power Supplies (RMPS).
* Induction Heating (IH).
* Electronic Ballasts (EB).
* High Voltage DC Transmission (HVDC).
* Static VAR Compensation (SVC).

## Basic Dynamic Applications:

* General DC Motor Control.
* General AC Motor Control.
* Control of Squirrel Cage (Short Circuit Rotor) Induction Motors.
* Control of Wound Rotor (Slip Ring Rotor) Induction Motors.
* Linear Induction Motor Control.
* Synchronous Motor Control.
* Universal Motor Control.
* Stepper Motor Control.
* Reluctance Motor Control.

##  Other Significant Applications:

* Lighting and Light Control Systems.
* Heating and Cooling Systems.
* Soldering and Welding Systems.
* Melting and Hardening Systems.
* Screening and Grinding Systems.
* Elevator and Crane Systems.
* Escalator and Conveyor Systems.
* Pump and Compressor Systems.
* Ventilation and Fan Systems.
* Alternative Energy Source Systems.
* Battery Charging and Energy Storage Systems.
* Electric Transportation and Electric Vehicle Systems.
* Space and Military Vehicle Systems.
* Earth Excavation and Mining Systems.

***

Additionally, Power Electronics is extensively integrated into interdisciplinary fields such as Industrial Automation, Mechatronics, and Robotics.

### LITHIUM ION BATTERY TECHNOLOGY
Research and development activities on secondary (rechargeable) lithium-ion batteries are gaining increasing significance due to the growing demand for portable electric and electronic devices, as well as the rising importance of electric cars in the transportation sector. Lithium-ion batteries, with their high energy density and non-toxic nature, have become preferred choices for mobile phones, laptops, small household appliances, and are favored by environmentally conscious designers and consumers due to their low CO2 emission levels.

In the past, lithium-ion batteries, commonly used in portable household appliances, have seen their importance rise with the increasing need for energy storage systems amidst diminishing energy resources. This trend is expected to further escalate with the increasing production of electric cars in the near future.

This article provides a brief introduction to lithium-ion battery technology, discussing its history and the research and development efforts that have been undertaken.

![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Transporter-Rover/blob/main/wiki_images/WhatsApp%20G%C3%B6rsel%202024-01-04%20saat%2001.32.38_9f7b2661.jpg)

### WHAT IS LITHIUM-ION BATTERY?

Rechargeable batteries are commonly known as secondary batteries. They are electrochemical cells that can be recharged and reused after discharge. Table 1 below provides a general comparison of lithium-ion batteries with other secondary batteries such as silver-zinc, nickel-zinc, and nickel-hydrogen, highlighting their advantages and disadvantages [X].

## Advantages:

* Maintenance-free due to a sealed cell design.
* Long lifespan.
* Wide operating temperature range.
* Extended shelf life.
* Rapid charging capability.
* High-power discharge capacity.
* High energy efficiency.
* High specific energy and energy density.
* Lack of memory effect.
## Disadvantages:

* Cost.
* Degradation at high temperatures.
* Requirement for protective circuits.
* Capacity loss or thermal degradation due to overcharging.

***
###  Advantages and Disadvantages of Rechargeable Lithium-Ion Batteries
| Advantages | Disadvantages |
| --- | --- |
| `Sealed cell design, requiring no maintenance` | `Higher cost` | 
| `Long lifespan` |  `Degradation at high temperatures'  |
| `Wide operating temperature range` |  `Need for protective circuits`  |
| `Extended shelf life` |  `Capacity loss or thermal degradation due to overcharging`  |
| `Rapid charging capability` |    |
| `High-power discharge capacity` |  |
| `High energy efficiency` | |
| `High specific energy and energy density` |  |
| `Lack of memory effect` |   |
***
Table X: Advantages and Disadvantages of Rechargeable Lithium-Ion Batteries


### Working Principle of Lithium-Ion Battery:

In rechargeable lithium-ion batteries, cells, responsible for generating and storing energy like in other battery systems, consist primarily of three main components: anode, cathode, and electrolyte. These components play crucial roles in the overall functionality of the battery.

The anode serves as the negative electrode, while the cathode functions as the positive electrode. Positive electrodes typically consist of metal oxides with tunnel or layered structures (LiMOx). On the other hand, negative electrode materials exhibit layered structures. These structures enable the mutual exchange of Li ions between the positive and negative electrodes during the charge and discharge of the cell/battery. This displacement is defined as a topotactic reaction.

In this reaction, the active materials in the anode and cathode host lithium, which moves as a guest from one electrode to another. Figure XI provides a schematic representation of a lithium-ion cell and the reactions occurring at the negative and positive electrodes (Table XI).

![](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Transporter-Rover/blob/main/wiki_images/WhatsApp%20G%C3%B6rsel%202024-01-04%20saat%2001.06.41_38b397c2.jpg)


### How Lithium-Ion Batteries Are Charged and Discharged?

Firstly, let's define some terms: "Capacity" indicates the maximum amount of energy a battery can store and is given in Ampere-hours (Ah); for example, a 10Ah battery can provide a current of 10 Amperes for 1 hour or 1 Ampere for 10 hours. The "state of charge" reflects how much capacity of the battery has been filled. "Nominal voltage" indicates the voltage a fully charged battery provides under normal conditions. "Terminal voltage" is the voltage the battery provides at a specific moment. A notable characteristic of lithium-ion batteries is that their state of charge is related to the terminal voltage, allowing us to estimate the state of charge by measuring the terminal voltage. Lastly, the manufacturer's specified "current constant" (C) is used as an indicator of the battery's instantaneous power, representing how quickly the battery can be discharged or the maximum instantaneous current it can deliver. For instance, a 1C battery can be discharged from full to empty in 1 hour, while the commonly available 45C batteries on the market can be discharged in approximately 1.5 minutes. A 5000mAh 45C battery can deliver a current of 225 Amperes, which is a significant power that can have serious consequences if not handled carefully.

Charging currents range from 0.5C to 2C, while the capacity of the battery and the current constant are largely independent of each other.

Understanding the state of charge from the terminal voltage makes charging lithium-ion batteries relatively straightforward. To charge the battery, a constant current of 1C is applied until the battery reaches its "maximum terminal voltage." Once this voltage is reached, the voltage is stabilized, and the current is allowed to decrease slowly until the battery is fully charged.

However, there are two crucial points to consider during charging and discharging. Firstly, fully charged and fully discharged terminal voltage values are critical. While charging, the battery is not fully charged at 4.20V terminal voltage, and if it exceeds the maximum terminal voltage allowed for these batteries, which is 4.26V, it can catch fire. Similarly, if it drops below 3V, it can be damaged beyond repair. The second point is a bit more complex: Suppose we need a battery for our laptop with a nominal voltage of 7.4V. We can achieve this by connecting two lithium-ion batteries in series. When charging and discharging these batteries, looking only at the total voltage, we can see that the battery works normally for a while, but as we charge and discharge it, it begins to deteriorate. This is because the capacities of the two batteries connected in series are not equal. As we charge and discharge the battery, the battery with lower capacity reaches its maximum terminal voltage of 4.26V earlier. Since the battery with larger capacity is still less full at that time, its terminal voltage is lower. When the total voltage reaches the maximum value of 2×4.26 = 8.52V, the battery with smaller capacity exceeds its maximum terminal voltage and gets damaged. Therefore, in applications where a high voltage is created by connecting a large number of lithium-ion batteries in series (such as electric cars), circuits are placed on each battery terminal to monitor the voltage and eliminate excess current if necessary. This may require quite complex systems, and it is one of the challenges in designing electric vehicles. There is such a device in the batteries of your mobile phone and computer, and the battery has more than two terminals to allow the phone to communicate with this device.

### Software part of the AGV system
## Collision Avoidance
The collision avoidance system implemented in the autonomous warehouse robot is a
sophisticated integration of sensor technologies and dynamic trajectory adjustments. Utilizing a
combination of ultrasonic and infrared sensors, the robot continuously scans its environment to detect
both fixed and moving obstacles. These sensors have proven effective in various studies. When an
obstacle is detected, the robot's algorithms calculate the optimal path adjustment, allowing it to
either maneuver around the obstacle or come to a complete stop. This real-time response ensures the
safety of the robot and the goods it transports, minimizing the risk of collisions in the dynamic
warehouse setting.

## Line Tracking Management
The robot's navigation is primarily based on a robust line tracking system. Algorithms
continuously analyze the feedback from line sensors to ensure the robot stays on the designated
path. In cases where the line is interrupted or deviates due to unforeseen circumstances, the robot
employs advanced algorithms to autonomously re-establish the correct path. This capability
enables the robot to navigate reliably even in situations where the lines may be partially obscured
or distorted.

## Dynamic Path Planning
To adapt to unforeseen obstacles or changes in the warehouse layout, the autonomous
robot employs dynamic path planning algorithms. These algorithms continuously analyze the
surroundings, taking into account real-time data from sensors. By calculating alternative routes,
the robot can efficiently navigate around obstacles and optimize its path to reach its destination in
the most time-effective manner. This adaptability is crucial for the robot's efficiency in a dynamic
and evolving warehouse environment.

## Image Processing for Parking
Upon reaching the delivery or charging point, the robot utilizes advanced image processing
techniques for optimal parking. Equipped with cameras, the robot captures images of its
surroundings and analyzes them to identify the most suitable parking area. This involves
recognizing the available space, avoiding other objects or robots, and ensuring a secure and
efficient parking maneuver. This image processing capability enhances the robot’s ability to
operate seamlessly within the warehouse infrastructure.

## Object Recognition and Waiting State
For safety during the waiting state between objects or vehicles, the robot incorporates
sophisticated object recognition capabilities. These capabilities allow the robot to identify and
differentiate between various objects, ensuring that it parks in a secure location. The waiting state
is initiated when the robot is positioned between two objects or vehicles, providing a safe and
strategic location within the warehouse. This proactive safety measure prevents potential
collisions during idle periods.

## Emergency Stop Mechanism
As a fail-safe measure, the autonomous robot is equipped with a rapid emergency stop
mechanism. In the event of critical errors, system malfunctions, or unforeseen circumstances
jeopardizing safety, the robot can execute an immediate emergency stop. This halts all
movements, preventing potential accidents or damage to the robot, goods, or surrounding
infrastructure. The emergency stop mechanism aligns with industry standards for safety in
autonomous systems.

## Conclusion
In the context of our autonomous warehouse robot project, where open computing
environments play a pivotal role, the inherent susceptibility to diverse security threats necessitates a
comprehensive understanding of potential risks. This paper has undertaken a survey of security threats
prevalent in such systems, shedding light on the challenges that can impede the seamless operation of
our autonomous robot. Additionally, we have delved into an exploration of prominent protection
mechanisms devised to counteract these threats.
Our investigation reveals a myriad of proposed techniques; however, it is crucial to acknowledge
that not all of these solutions are equally practical within the dynamic landscape of autonomous
warehouse robotics. Striking a balance between robust security measures and operational feasibility
poses a continual challenge in the implementation of protection mechanisms.
Despite the strides made in security research, it is evident that there is still work to be done.
Remaining security issues must be satisfactorily addressed to ensure the widespread acceptance and
realization of the full potential of autonomous warehouse robotics. The dynamic and unpredictable
nature of warehouse environments demands adaptive and resilient security solutions.
As we progress with our autonomous warehouse robot project, it becomes increasingly apparent
that ongoing research is imperative. Only through a commitment to innovation and continuous
improvement can we fortify our system against emerging threats, ensuring not only the safety and
security of the robot but also facilitating its seamless integration into warehouse operations. In this
pursuit, our project aligns with the broader goal of advancing the mobile agent paradigm and
contributing to the evolution of autonomous systems in open computing environments.

### References:
* [1] H. Hu, X. Jia, K. Liu, and B. Sun, “Self-adaptive traffic control model with behavior trees and reinforcement learning for agv in industry 4.0,” IEEE Transactions on Industrial Informatics, vol. 17,  no. 12, pp. 7968– 7979, 2021.
* [2] H. Mart´ınez-Barbera and D. Herrero-P ´ erez, “Autonomous navigation of ´ an automated guided  vehicle in industrial environments,” Robotics and Computer-Integrated Manufacturing, vol. 26, no. 4, pp. 296–311, 2010.
* [3] X. Li, J. Wan, H.-N. Dai, M. Imran, M. Xia, and A. Celesti, “A hybrid computing solution and 
resource scheduling strategy for edge computing in smart manufacturing,” IEEE Transactions on 
Industrial Informatics, vol. 15, no. 7, pp. 4225–4234, 2019.
* [4] A. Gao, R. R. Murphy, W. Chen, G. Dagnino, P. Fischer, M. G. Gutierrez, D. Kundrat, B. J. Nelson, N. 
Shamsudhin, H. Su et al., “Progress in robotics for combating infectious diseases,” Science Robotics, 
vol. 6, no. 52, p. eabf1462, 2021. 
* [5] J. Shang, J. Zhang, and C. Li, “Trajectory tracking control of agv based on time-varying state 
feedback,” EURASIP Journal on Wireless Communications and Networking, no. 1, pp. 1–12, 2021. 
* [6] M. De Ryck, M. Versteyhe, and F. Debrouwere, “Automated guided vehicle systems, state-of-theart control algorithms and techniques,” Journal of Manufacturing Systems, vol. 54, pp. 152–173, 2020.
* [7] M. Labbe and F. Michaud, “Rtab-map as an open-source lidar and visual ´ simultaneous 
localization and mapping library for large-scale and longterm online operation,” Journal of Field 
Robotics, vol. 36, no. 2, pp. 416–446, 2019. 
* [8] K. Eckenhoff, P. Geneva, J. Bloecker, and G. Huang, “Multi-camera visual-inertial navigation with 
online intrinsic and extrinsic calibration,” in 2019 International Conference on Robotics and 
Automation (ICRA). IEEE, 2019, pp. 3158–3164.
* [9] Mathew Gadd, Paul Newman. “A Framework for Infrastructure-Free Warehouse Navigation”. IEEE 
International Conference on Robotics and Automation, 2015. 
* [10] Ganesan P, G.Sajiv , Megalan Leo.l. “Warehouse Management System using Microprocessor 
Based Mobile Robotic Approach”. Third International Conference on Science Technology Engineering 
& Management,2017.
* [11] Kaveh Azadeh, René de Koster, and Debjit Roy. “Robotized and Automated Warehouse Systems 
Review and Recent Developments”, 2017. 
* [12] Mr. Aniket Avinash Naik, Mrs. Meghana R Khare. Study of “WebSocket Protocol for Real-Time 
Data Transfer”.International Reasearch Journal of Engineering and Technology,2020. 
* [13] Liu Qigang, Xiangyang Sun. “Research of Web Real-Time Communication Based on Web 
Socket”.International Journal of Communications,Networks and System Sciences,January 2012. 
* [14] Abdullah Saleh Alqahtani, Robert Goodwin. “E-commerce Smartphone Application”. 
International Journal of Advanced Computer Science and Applications, Vol. 3, No.8,2012.
* [15] I. Draganjac, D. Miklic, Z. Kova ´ ciˇ c, G. Vasiljevi ´ c, and S. Bogdan, ´ “Decentralized control of 
multi-agv systems in autonomous warehousing applications,” IEEE Transactions on Automation 
Science and Engineering, vol. 13, no. 4, pp. 1433–1447, 2016.
* [16] X. Pan, J. Shi, P. Luo, X. Wang, and X. Tang, “Spatial as deep: Spatial cnn for traffic scene 
understanding,” in Proceedings of the AAAI Conference on Artificial Intelligence, vol. 32, no. 1, 2018.
* [17] B. Guan, P. Vasseur, C. Demonceaux, and F. Fraundorfer, “Visual odometry using a homography 
formulation with decoupled rotation and translation estimation using minimal solutions,” in 2018 
IEEE International Conference on Robotics and Automation (ICRA). IEEE, 2018, pp. 2320–2327.
* [18] C. Zhao, B. Fan, J. Hu, Q. Pan, and Z. Xu, “Homography-based camera pose estimation with 
known gravity direction for uav navigation,” Science China Information Sciences, vol. 64, no. 1, pp. 1–
13, 2021.
* [19] D. Fox, W. Burgard, and S. Thrun, “The Dynamic Window Approach to Collision Avoidance,” IEEE 
Robotics Automation Mag., Mar. 1997.
* [20] Design and Development of an Automated Guided Vehicle, Georgios Kaloutsakis The Johns Hopkins University Department of Mechanical Engineering Baltimore, MD 21218, U3.A.
* [21] V. Adams and A. Askenazi, Building Better Producis with Finite Element Analysis, Onword Press, U.S.A., 1999.
* [22] “AGV Automated Guided Vehicles types of Battery”. [Online]. Available: https://www.agvnetwork.com/agv-types-ofbattery. [Accessed: 01-Nov.-2019].
* [23] Design and Control of Material Transport System for Automated Guided Vehicle, Wu Xing, Lou Peihuang, Cai Qixiang, Zhou Chidong, Shen ke, Jin chen College of Mechanical and Electrical Engineering Nanjing University of Aeronautics and Astronautics Nanjing, P. R. China,2012.
* [24] Design and Control of Material Transport System for Automated Guided Vehicle, Wu Xing, Lou Peihuang, Cai Qixiang, Zhou Chidong, Shen ke, Jin chen College of Mechanical and Electrical Engineering Nanjing University of Aeronautics and Astronautics Nanjing, P. R. China,2012.
* [25] https://cdn.t3kys.com/media/upload/userFormUpload/brsVjKcxuF4eWPb0xGMyaXzDa1KKAsmu.pdf.
* [26] Design and Development of an Automated Guided Vehicle for Educational Purposes, Khosro Bijanrostami Submitted to the Institute of Graduate Studies and Research in partial fulfillment of the requirements for the Degree of Master of Science in Mechanical Engineering Eastern Mediterranean University September 2011 Gazimağusa, North Cyprus
* [27]. Yoshio, M., Brodd, R.J. and Kozawa, A., 2009. Lithium-Ion Batteries:Science and Technologies, Springer Science and Business Media, Newyork, USA, pp. 1-7.
* [28] Hackney, S.A. and Kumar, R.V., 2010. High Energy Density Lithium Batteries, Wiley-VCH Verlag GmbH, Weinheim, pp. 70-73.
* [29] Linden, D. and Reddy, T.B., 2002. Handbook of Batteries, Third Eddition, McGraw-Hill, Bölüm 22 ve 35.
* [30] Ozawa, K., 2009. Lithium Ion Rechargeable Batteries, Wiley-VCH Verlag GmbH, Weinheim, pp. 5-8.
* [31] Nazri, G.A. and Pistoia, G., 2009. Lithium Batteries: Science and Technology, Springer Science and Business Media, Newyork, pp. 8-11.
* [32] Uysal, M., Karslıoğlu, R., Guler M.O., Alp, A. and Akbulut, H., 2009. Rod and wire like morphologies of thin oxide developed with plasma oxidation after electro deposition, Materials Letters, 63, 422-424.
* [33] Walter, A., Schalkwijk, V. and Scrosati, B., 2002. Advances in Lithium-Ion Batteries, Kluwer Academic/ Plenum Publishers, New York, pp. 30-42.
* [34] Besenhard, J.O., 2008. Handbook of Battery Materials, John Wiley & Sons, pp. 50-72.
* [35] Dahlin, G.R. and Strom, K.E., 2010. Lithium Batteries:Research, Technology and Applications, Nova Science Pub Incorporated, pp. 32-51
* [36] http://search.usa.gov/search?utf8=&affiliate=web-sdmg-uspto.gov&query=lithium+ion+battery&go=Go, ziyaret tarihi: 6.5.2012.
* [37] https://www.sciencedirect.com/science/article/abs/pii/S1369847818301414,
* [38] https://www.sciencedirect.com/science/article/abs/pii/S0968090X18302134
* [39] M. Gerdts, S. Karrenberg, B. Mueller-Bessler, G. Stock, '‘Generating locally optimal trajectories for an
automatically driven car’' Optimization and Engineering (2009)
* [40] J. Alonso et al. Cartography for cooperative manoeuvres: autopia’s new cartography system for
cooperative manoeuvres among autonomous vehicles Journal of Navigation (2011)
* [41] https://www.ijcai.org/Proceedings/77-2/Papers/002.pdf

***

