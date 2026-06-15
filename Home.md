# Project Objective
At the beginning of the project, we collaborated with another team on utilizing the robot's companion mode to enable it to walk freely alongside its owner, mimicking a dog. Subsequently, it was decided to split the project, with our team focusing on the robot's response to a leash. The ultimate goal is to merge the projects to create a unified functionality that simulates walking a dog on a leash.


# Focus on Leash Tugs
Initially, we sought to determine whether the robot possessed a built-in function capable of detecting leash tugs, which we could then refine and adapt to our needs. We thoroughly reviewed the robot's SDK and even reached out to the robot's creators, eventually confirming that no such function existed.

Consequently, we decided to develop this functionality ourselves by building a machine learning model designed to detect tugs based on various robotic metrics. To achieve this, we aimed to extract relevant data from the robot that could serve to identify these tugs.
(Due to time constraints, the experiment focused exclusively on leash tugs while the robot was static, rather than in motion).


# Data Extraction from the Robot
We scanned the SDK to understand how to extract the following data from the robot: temperature, motor joint angles, torque values for each motor, and the robot's spatial orientation (rotation, acceleration, and angle across all three axes). We successfully extracted these parameters from the LowState class located in the path unitree_sdk2py.idl.unitree_go.msg.dds ([link](https://github.com/unitreerobotics/unitree_sdk2_python/blob/master/unitree_sdk2py/idl/unitree_go/msg/dds_/_LowState_.py)).

The relevant data was extracted in stages:

## Motor Data
The GO2 robot has 4 legs, each featuring 3 joints (motors):
* 4 Legs: Front Right (FR), Front Left (FL), Rear Right (RR), Rear Left (RL)
* 3 Joints per leg: Hip, Thigh, Calf
* Total: 12 motors (4×3).
We developed code to read the torque values of each motor at every instance the robot broadcasts data (approximately every 2 milliseconds). The code saves this data into a new file named _motor_data.txt_.

### The _all_motors.py_ Script:
* Utilizes DDS (Data Distribution Service) – a standard robotics communication protocol.
* Listens to the "rt/lowstate" topic, which broadcasts real-time motor states.
* Upon receiving a state update from the robot (every ~2ms), it:
> * Reads the estimated torque (tau_est) for each motor.
> * Writes the torque in Newton-meters (Nm) for each joint to the motor_data.txt file.

Output Example:
`Plaintext`
`Motor Data Update`
`===================================`
`Front Right (FR):`
  `Hip (Motor 0): 1.25 Nm`
  `Thigh (Motor 1): 3.40 Nm`
  `Calf (Motor 2): 2.10 Nm`

`Front Left (FL):`
  `Hip (Motor 3): 1.30 Nm`
  `...`

Subsequently, we developed an enhanced script that performs the same function (extracting torque values into _motor_data.txt_) while additionally recording the exact angle of each motor at that same timestamp, also at 2ms intervals:

### The _motor_and_angle.py_ Script:
* Connects to the robot in the same manner as all_motors.py (via DDS, listening to "rt/lowstate").
* Upon receiving a state update from the robot (every ~2ms), it:
> * Reads the estimated torque (tau_est) for each motor.
> * Reads the joint angle (q) for each motor, representing its current position/pose.
> * Writes both parameters to the motor_data.txt file:
> > * Torque in Newton-meters (Nm)
> > * Angle in radians (rad)

Output Example:
`Plaintext`
`Motor Data Update`
`===================================`
`Front Right (FR):`
  `Hip (Motor 0):`
    `- Torque: 1.25 Nm`
    `- Angle: 0.523 rad`
  `Thigh (Motor 1):`
    `- Torque: 3.40 Nm`
    `- Angle: -0.785 rad`
  `Calf (Motor 2):`
    `- Torque: 2.10 Nm`
    `- Angle: 1.571 rad`

`Front Left (FL):`
  `Hip (Motor 3):`
    `- Torque: 1.30 Nm`
    `- Angle: 0.510 rad`
  `...`