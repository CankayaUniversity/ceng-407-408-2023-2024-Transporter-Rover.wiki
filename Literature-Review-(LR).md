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