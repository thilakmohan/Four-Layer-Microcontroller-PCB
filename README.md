\# Arduino Multi-Sensor Training Robot PCB – Four-Layer Design



\*\*PCB Design | Altium Designer | Four-Layer PCB | Arduino | Robotics | Embedded Systems\*\*



\## Project Overview



This project presents the design of a four-layer Arduino-based Multi-Sensor Training Robot PCB using Altium Designer. The board integrates microcontroller interfacing, motor control, sensor connectivity, communication peripherals, and supporting electronic circuits into a unified hardware platform for robotics experimentation and embedded systems development.



\## PCB Design Gallery



\### 3D PCB Visualization



\\<table> \\<tr> \\<th align="center">Top-Side View\\</th> \\<th align="center">Bottom-Side View\\</th> \\</tr> \\<tr> \\<td align="center">\\<img src="Images/Top\_Layer\_PCB.png" width="100%" alt="3D PCB Top View">\\</td> \\<td align="center">\\<img src="Images/Bottom\_Layer\_PCB.png" width="100%" alt="3D PCB Bottom View">\\</td> \\</tr> \\</table>



\### Circuit Schematic



\\<p align="center"> \\<img src="Images/Schematic.png" width="100%" alt="Arduino Robot PCB Schematic"> \\</p>



\## Four-Layer PCB Routing



\\<table> \\<tr> \\<th align="center">Top Copper Layer\\</th> \\<th align="center">First Inner Layer\\</th> \\</tr> \\<tr> \\<td>\\<img src="Images/Top\_Layer.png" width="100%" alt="Top Copper Layer">\\</td> \\<td>\\<img src="Images/1st\_innerlayer.png" width="100%" alt="First Inner Layer">\\</td> \\</tr> \\<tr> \\<th align="center">Second Inner Layer\\</th> \\<th align="center">Bottom Copper Layer\\</th> \\</tr> \\<tr> \\<td>\\<img src="Images/2nd\_InnerLayer.png" width="100%" alt="Second Inner Layer">\\</td> \\<td>\\<img src="Images/Bottom\_layer.png" width="100%" alt="Bottom Copper Layer">\\</td> \\</tr> \\</table>



\## Hardware Architecture



| Functional Block       | Components / Interfaces                      |

| :--------------------- | :------------------------------------------- |

| Microcontroller        | Arduino Nano                                 |

| Motor Control          | L293D motor driver (as labeled in schematic) |

| Wireless Communication | Bluetooth TX/RX                              |

| Distance Measurement   | Ultrasonic Trigger/Echo                      |

| Temperature Sensing    | LM35                                         |

| Light Sensing          | LDR                                          |

| Line Detection         | Line sensor interfaces                       |

| Infrared Interface     | TSOP4838 IR receiver                         |

| Actuator Interface     | Servo motor                                  |

| User Feedback          | LEDs and buzzer                              |

| Communication          | I2C (SCL/SDA)                                |



> \*\*Component verification:\*\* The schematic image labels the motor driver as L293D, while the downloaded project folder mentions L298D. Confirm the exact IC using the original Altium schematic and BOM.



\## Four-Layer PCB Architecture



| Layer   | Description               |

| :------ | :------------------------ |

| Layer 1 | Top copper routing        |

| Layer 2 | First inner copper layer  |

| Layer 3 | Second inner copper layer |

| Layer 4 | Bottom copper routing     |



The design includes individual visualizations of all four copper layers and 3D views of both PCB sides.



\## Design Tools



\- Altium Designer – Schematic capture and PCB layout.

\- Altium 3D Visualization – Component placement and board inspection.



\## Repository Structure



```text

Four-Layer-Microcontroller-PCB/

├── Images/

│   ├── Schematic.png

│   ├── Top\_Layer.png

│   ├── 1st\_innerlayer.png

│   ├── 2nd\_InnerLayer.png

│   ├── Bottom\_layer.png

│   ├── Top\_Layer\_PCB.png

│   └── Bottom\_Layer\_PCB.png

├── Microntroller Circuit/

│   └── Altium Designer project files

├── Arduino\_Robot\_Board\_PCB\_4Layer\_Project\_Document.pdf

├── Output Reports.PDF

└── README.md

```



\## Project Documentation



\- \[Four-Layer PCB Project Documentation](Arduino\_Robot\_Board\_PCB\_4Layer\_Project\_Document.pdf)

\- \[PCB Output Reports](Output%20Reports.PDF)

\- \[Altium Designer Project Files](Microntroller%20Circuit/)



\## Key Learning Outcomes



\- Schematic capture and electronic circuit integration.

\- Four-layer PCB architecture and copper routing.

\- Component placement and footprint management.

\- Microcontroller and peripheral interfacing.

\- Motor driver and sensor integration.

\- PCB visualization and design documentation.



\## Applications



\- Robotics development and experimentation.

\- Embedded systems training.

\- Sensor interfacing and motor control.

\- Hardware prototyping and PCB design education.



\## Author



\*\*Thilak M\*\*



B.Tech – Electronics and Communication Engineering



\[GitHub Profile](https://github.com/thilakmohan)



\---



\*Designed using Altium Designer.\*



