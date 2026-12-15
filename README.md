# Subhanjal Pant

👋 **Scanned the QR code on my CV?** You're in the right place. Every project below has its demo video, report and code linked.

Mechanical engineering graduate (Pulchowk Campus, IOE, Tribhuvan University) working on robotics, controls and reinforcement learning. I like building the whole system: mechanical design, embedded hardware and software.

📧 [subhanjal1500@gmail.com](mailto:subhanjal1500@gmail.com) · 💻 [GitHub profile](https://github.com/Subhanjal-Pant)

**Research interests:** Mechatronics · Agricultural Robotics · Embedded Systems · Controls · Mobile Manipulation · AI and Deep Learning

---

## Projects

### 1. Pneumatic Height Control Testbed (Final Year Project)
*Nov 2025 – May 2026*
- Designed and fabricated a pneumatic dual-plate testbed using lathe machining, welding, and frame assembly.
- Integrated ESP-32, VL53L0X ToF sensors, pressure transducers, and IMU with onboard Kalman filtering for state estimation.
- Evaluated Bang-Bang, PID, and Fuzzy Logic controllers on step tracking and load rejection across payloads.
- 🎥 [Video](https://youtu.be/A6J-VvktwPM) · 📄 [Summary](https://drive.google.com/file/d/1x3bbpXVYib-EsDWX1-1_8-yDmDbCax86/view?usp=sharing) · 📄 [Report](https://drive.google.com/file/d/1BVX5RKA6BfRetUfv-m5ospAxa5p3hLmN/view?usp=sharing) · 🛠️ [CAD](https://grabcad.com/library/final-year-project-experimental-bench-assembly-1)

### 2. Constrained RL for Pneumatic Height Control
*Jul 2026 – Present*
- Manuscript in preparation: benchmarking PPO against gain-scheduled PID for height tracking.
- Built a 7-state non-isothermal simulator (RK4, compressible orifice flow) of the air spring testbed with binary solenoid actuation, matched to firmware PWM logic for sim-to-real fidelity.
- Trained a Lagrangian-constrained PPO policy (Gymnasium) meeting tracking-accuracy and valve duty-rate limits; reduced chattering and non-settling setpoints via cost-scheduling redesign.
- 💻 [Code](https://github.com/Subhanjal-Pant/PPO-height-control)

### 3. Autonomous Navigation with Differential Drive Robot
*Feb 2025 – Apr 2025*
- Simulated a differential drive robot in ROS 2 Humble and Gazebo Classic, implementing physical kinematics and LiDAR integration.
- Built occupancy-grid maps with SLAM Toolbox and deployed Nav2 path planning, with custom ROS 2 nodes.
- 🎥 [Video](https://youtu.be/y4XCQdMSPc4) · 💻 [Code](https://github.com/Subhanjal-Pant/Autonomous-navigation-using-nav2)

### 4. 6-DOF Manipulator Motion Planning & Control
*Oct 2026 – Present*
- Built a ROS 2 Humble, Gazebo, and MoveIt 2 simulation of a 6-DOF Unitree arm, with custom C++ nodes for collision-aware trajectory execution.
- Implemented vision-guided pick and place: detects a red ball and places it in a rack, adapting approach direction and grasp pose to arbitrary positions with no hardcoded coordinates.
- Containerized the ROS 2 environment with Docker and Dev Containers for reproducible deployment.
- 🎥 [Video](https://youtu.be/ve2OA9rX9lM) · 💻 [Code](https://github.com/Subhanjal-Pant/unitree-d1-gazebo-simulation)

### 5. Circuit Craft Educational Platform
*2024 · Ministry of Education sponsored*
- Designed a five-station STEM demonstration platform (logic gate arrays, Tesla coil) for secondary students.
- 📄 [Report](https://drive.google.com/file/d/19_iQMUmIXofVhk5NAWX3TBLhI-JB89UH/view?usp=sharing)

---

## Experience
1. **Research Intern, Tomato Harvesting Automation — Nepal Academy of Science and Technology (NAST)**, Kathmandu, Dec 2025 – Feb 2026
   - Designed in CAD, 3D-printed and fabricated mechanical parts, including a robotic gripper and gears, and integrated electronics for a tomato-picking mechanism.
2. **Trainee Intern — National Innovation Center (NIC)**, Kathmandu, Aug 2025 – Nov 2025
   - Trained in metal welding and lathe machining; built Arduino projects with HC-05 Bluetooth and motor control.

## Education
- **Bachelor in Mechanical Engineering**, Tribhuvan University, Pulchowk Campus (IOE), 2022 – 2026. First Division (71.96%) · WES-evaluated GPA: 3.24/4.0
- **Relevant coursework:** Control Systems, Basic Electronics, Basic Electrical Engineering, Finite Element Method, Metrology, Dynamics, Thermodynamics, C Programming, MATLAB, Linear Algebra, Maple

## Technical Skills
- **Embedded & Electronics:** ESP-32, Arduino, Sensor Integration & Calibration (ToF, IMU, Pressure), Soldering, Point-to-Point Wiring
- **Controls & Robotics:** PID/Fuzzy Logic, PPO (Proximal Policy Optimization), Kalman Filter (ToF-IMU fusion), Sensor Fusion, ROS 2 Humble, Gazebo Classic, Nav2, MoveIt 2
- **Programming & ML:** C, C++, Python, NumPy, Pandas, Scikit-learn, OpenCV
- **CAD & Fabrication:** SolidWorks, Lathe Machining, Welding, Additive Manufacturing
- **Tools:** Linux, Git/GitHub, Docker, LaTeX, Zotero

## Honors & Achievements
- **National Rank 188 (Top 1.25%):** 188th of ~15,000 in the nationwide IOE Entrance Exam; full merit scholarship.
- **ANSWER Nepal Scholar:** Multi-year academic need and merit-based scholarship, held since grade 9.
- **National STEAM Competition Participant:** Presented *Circuit Craft* nationally, selected by Nepal's Ministry of Education.

---

More code: [github.com/Subhanjal-Pant](https://github.com/Subhanjal-Pant)
