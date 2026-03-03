# Closed-Loop-Cruise-Control-Using-PID-Simulink
Designed and validated a closed-loop Cruise Control system using PID control in MATLAB/Simulink, including longitudinal vehicle modeling, transfer function derivation, DC gain analysis, time-domain performance evaluation, and disturbance rejection testing for autonomous vehicle applications.
Project Overview

This project presents the design and simulation of a Closed-Loop Cruise Control System using MATLAB/Simulink. The system maintains a desired vehicle speed by automatically adjusting throttle input using PID control under varying load and disturbance conditions such as road slope and aerodynamic drag.

The project integrates:

Vehicle longitudinal dynamics modeling

Transfer function derivation using Laplace transform

PID controller tuning

Disturbance modeling

Time response analysis

Speed visualization through a speedometer


2️   Objective

Maintain constant vehicle speed

Reduce steady-state error

Minimize overshoot

Improve disturbance rejection

Analyze system performance in time and frequency domain

4️ System Components – Detailed Explanation


🔹 1. Reference Input (Set Speed)
•	Driver sets desired speed (e.g., 100 km/h)
•	This acts as reference signal r(t)
________________________________________
🔹 2. Comparator (Error Calculation)
Error = Desired Speed – Actual Speed
e(t)=r(t)−y(t) 
________________________________________
🔹 3. PID Controller (ECU Logic)
Implements:
u(t)=Kpe(t)+Ki∫e(t)dt+Kdde(t)/dt
P → Immediate correction                                                                                                                                                                                                             I → Removes steady-state error
D → Reduces overshoot
Acts like vehicle ECU.
________________________________________
🔹 4. Plant (Vehicle Model)
Vehicle longitudinal dynamics modeled using Newton’s law:
M dv/dt=F engine – F drag−  F slope 
Where:
•	m = Vehicle mass
•	Fdrag = Aerodynamic resistance
•	Fslope = Road disturbance
________________________________________
5️  Mathematical Modeling Using Laplace Transform
From:
M dv/dt+ bv=F 
Taking Laplace Transform:
(ms+b)V(s)=F(s) 
Transfer Function:
G(s)=V(s)/F(s)=1/ms+b 
This is first-order system.
________________________________________ 
6️ DC Gain Analysis

DC Gain = System gain at s = 0
G(0)=1/b 
This determines steady-state speed sensitivity.
Higher DC gain → higher steady state speed
Lower DC gain → sluggish response
________________________________________
7️ Time Response Analysis

Evaluated parameters:
•	Rise Time
•	Settling Time
•	Peak Overshoot
•	Steady-State Error
________________________________________
Case 1: Only Proportional Control
Observation:
•	Fast response
•	Steady-state error exists
•	No perfect speed tracking
________________________________________
Case 2: PI Control
Observation:
•	Steady-state error removed
•	Overshoot present
________________________________________
Case 3: PID Control
Observation:
•	Minimal overshoot
•	Fast settling
•	Stable speed tracking
This matches classical control theory shown in your PDF.
________________________________________  

8  Disturbance Modeling (Very Important for Managers)
Disturbances introduced:
1.	Road slope (Hill climbing)
2.	Aerodynamic drag
3.	Load variation
When slope increases:
•	Speed drops temporarily
•	PID increases throttle
•	Speed returns to setpoint
This proves disturbance rejection capability.
________________________________________
 9 Simulation Results
 
 
Speed Response
•	Setpoint: 100 km/h
•	Overshoot: <5%
•	Settling time: ~4 sec
•	Steady-state error: ~0
________________________________________
Throttle Output
•	Increases during slope
•	Stabilizes once speed achieved
________________________________________
 10️⃣    Speedometer Visualization
 
 
 

Your model includes dashboard gauge block.
Industry relevance:
•	Used for driver HMI simulation
•	Validates real-time visualization
•	Used in HIL setups

