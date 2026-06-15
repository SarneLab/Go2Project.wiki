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

We developed a script to read the torque values of each motor at every instance the robot broadcasts data (approximately every 2 milliseconds). The code saves this data into a new file named _motor_data.txt_.

### The [all_motors.py](https://github.com/hadarasheri/Go2Project/blob/main/all_motors.py) Script:
> * Utilizes DDS (Data Distribution Service) – a standard robotics communication protocol.
> * Listens to the "rt/lowstate" topic, which broadcasts real-time motor states.
> * Upon receiving a state update from the robot (every ~2ms), it:
> > * Reads the estimated torque (tau_est) for each motor.
> > * Writes the torque in Newton-meters (Nm) for each joint to the _motor_data.txt_ file.


Output Example:


_Motor Data Update_


_===================================_


_Front Right (FR):_

  _Hip (Motor 0): 1.25 Nm_

  _Thigh (Motor 1): 3.40 Nm_

  _Calf (Motor 2): 2.10 Nm_



_Front Left (FL):_

  _Hip (Motor 3): 1.30 Nm_

  _..._


Subsequently, we developed an enhanced script that performs the same function (extracting torque values into _motor_data.txt_) while additionally recording the exact angle of each motor at that same timestamp, also at 2ms intervals:

### The [motor_and_angle.py](https://github.com/hadarasheri/Go2Project/blob/main/motor_and_angle.py) Script:
> * Connects to the robot in the same manner as all_motors.py (via DDS, listening to "rt/lowstate").
> * Upon receiving a state update from the robot (every ~2ms), it:
> > * Reads the estimated torque (tau_est) for each motor.
> > * Reads the joint angle (q) for each motor, representing its current position/pose.
> > * Writes both parameters to the motor_data.txt file:
> > > * Torque in Newton-meters (Nm)
> > > * Angle in radians (rad)

Output Example: 

Motor Data Update

===================================

Front Right (FR):

  Hip (Motor 0):

    - Torque: 1.25 Nm

    - Angle: 0.523 rad

  Thigh (Motor 1):

    - Torque: 3.40 Nm

    - Angle: -0.785 rad

  Calf (Motor 2):

    - Torque: 2.10 Nm

    - Angle: 1.571 rad


Front Left (FL):

  Hip (Motor 3):

    - Torque: 1.30 Nm

    - Angle: 0.510 rad

  ...



## IMU Data

The GO2 robot's IMU (Inertial Measurement Unit) provides three types of measurements:

Accelerometer: Measures acceleration along three axes [x, y, z] to detect motion and tilt.

Gyroscope: Measures angular velocity along three axes [x, y, z] to detect rotation.

RPY (Roll, Pitch, Yaw): Represents the robot's orientation angles across three directional axes:

* Roll: Side-to-side tilt.
* Pitch: Forward/backward tilt.
* Yaw: Horizontal rotation (heading/turning).

Total: 9 IMU values per measurement (3 + 3 + 3).

We developed a script to read the IMU data at every instance the robot broadcasts information (approximately every 2 milliseconds) and record it into a CSV file named _imu_from_lowstate.csv_.

### The [imu_7_5.py](https://github.com/hadarasheri/Go2Project/blob/main/imu_7_5.py) Script:
> * Utilizes DDS (Data Distribution Service) – the robotics communication protocol.
> * Listens to the "rt/lowstate" topic, which broadcasts real-time state data.
> * Upon receiving a state update from the robot (every ~2ms), it:
> > * Logs the timestamp indicating when the measurement was captured.
> > * Reads the 3 accelerometer values (accelerometer x, y, z).
> > * Reads the 3 gyroscope values (gyroscope x, y, z).
> > * Reads the 3 orientation angles (roll, pitch, yaw).
> > * Writes all 10 values (timestamp + 9 measurements) as a new row in the CSV file.

Output Example:

timestamp,acc_x,acc_y,acc_z,gyro_x,gyro_y,gyro_z,roll,pitch,yaw

1700000000.123,-0.05,0.02,9.81,0.001,-0.002,0.000,0.034,-0.012,1.571

1700000000.125,-0.04,0.03,9.80,0.002,-0.001,0.001,0.035,-0.011,1.572

1700000000.127,-0.06,0.01,9.82,0.000,-0.003,0.000,0.033,-0.013,1.571

...


# Pull Logging

Once we established a method to extract the required data from the robot, our goal was to record this information during various leash pulls while the robot remained in a static state (powered on and standing, but not walking). This was done to compile a comprehensive and diverse dataset for the model to learn from.

We categorized the target pull types based on the following parameters:

Horizontal Angle: Measured clockwise around the robot at: 0, 45, 90, 135, 180, 225, 270, 315. At 0, the person pulling stands directly facing the robot and pulls the robot toward them.

Vertical Angle (Pull Height): 15, 45.

Pull Duration: 1 second, 3 seconds.

Repetitions: Each unique pull configuration was repeated 10 times, resulting in a total of 8×2×2×10 = 320 recorded pulls.

We developed a structured script ([static_pull_info.py](https://github.com/hadarasheri/Go2Project/blob/main/static_pull_info.py)) based on our previous codebases to log these 320 pulls. For each pull, the following data was sampled at a frequency of 50 Hz (approximately every 20ms):

* Relative Timestamp: Resets to 0 at the start of each measurement.
* 9 IMU Values: Accelerometer (3) + Gyroscope (3) + RPY angles (3).
* IMU Temperature: Readings from the internal temperature sensor.
* 12 Motor Angles: The joint position (q) for each of the 12 motors.
* 12 Torque Values: The estimated torque (tau_est) for each motor.

Total: 34 values per row (1 timestamp + 10 IMU/temperature values + 12 motor angles + 12 torque values).

The script is highly user-friendly: it guides the operator by specifying exactly which pull configuration to execute next, allows a pull to be repeated if executed incorrectly, and supports pausing and resuming from the exact same checkpoint. (A lab assistant performed the pull measurements for us using this script. His pulls were strong enough to displace the robot from its equilibrium, forcing it to step in place to restore balance after each pull.)

The code saves each individual pull as a CSV file inside the [static_pull_data](https://github.com/hadarasheri/Go2Project/tree/main/static_pull_data) directory, using a unique naming convention that describes the precise configuration. For example, [static_pull_h0_v15_t1_rep1.csv](https://github.com/hadarasheri/Go2Project/blob/main/static_pull_data/static_pull_h0_v15_t1_rep1.csv) represents a horizontal angle of 0, a vertical angle of 15, a duration of 1 second, and the first repetition of this pull.

Sample Output for a Single Pull Log:

timestamp,acc_x,acc_y,acc_z,gyro_x,gyro_y,gyro_z,roll,pitch,yaw,imu_temp,FR_Hip_angle,FR_Thigh_angle,...,RL_Calf_torque

0.000,-0.05,0.02,9.81,0.001,-0.002,0.000,0.034,-0.012,1.571,42.5,0.523,1.234,...,2.10

0.020,-0.04,0.03,9.80,0.002,-0.001,0.001,0.035,-0.011,1.572,42.5,0.525,1.235,...,2.12

...


# Visual Inspection of Pull Data
The logged pulls were plotted into graphs and inspected visually.

Initially, we plotted all recorded parameters of a pull onto a single graph (these plots are located in the [full_data_graphs](https://github.com/hadarasheri/Go2Project/tree/main/full_data_graphs) directory and were generated using the [csv_to_graph.py](https://github.com/hadarasheri/Go2Project/blob/main/csv_to_graph.py) script). When we found that these comprehensive graphs were cluttered and difficult to interpret, we decided to separate the data into two distinct plots:

Torque Graph: The first plot isolates and documents only the motor torque values during the pull (located in the [torque_graphs](http://github.com/hadarasheri/Go2Project/tree/main/torque_graphs) directory and generated via [all_torques_to_graph.py](https://github.com/hadarasheri/Go2Project/blob/main/all_torques_to_graph.py)).

Non-Torque Graph: The second plot includes all recorded metrics except for torque. Additionally, we excluded the IMU temperature from this graph; since the temperature remained relatively constant and significantly higher than the other metrics, its scale compressed the more informative data, making details harder to see (located in the [no_torque_graphs](https://github.com/hadarasheri/Go2Project/tree/main/no_torque_graphs) directory and generated via [all_no_torques_to_graph.py](https://github.com/hadarasheri/Go2Project/blob/main/all_no_torques_to_graph.py)).

The three graphs for the sample pull h0_v15_t1_rep1 are attached below as examples:

![alt](https://github.com/hadarasheri/Go2Project/blob/main/full_data_graphs/full_data_plot_h0_v15_t1_rep1.png)

![alt](https://github.com/hadarasheri/Go2Project/blob/main/torque_graphs/torque_plot_h0_v15_t1_rep1.png)

![alt](https://github.com/hadarasheri/Go2Project/blob/main/no_torque_graphs/no_torque_plot_h0_v15_t1_rep1.png)


After deciding to focus on the two separated graph types, we developed two scripts ([t_graphs_to_pp.py](https://github.com/hadarasheri/Go2Project/blob/main/t_graphs_to_pp.py) and [no_t_graphs_to_pp.py](https://github.com/hadarasheri/Go2Project/blob/main/no_t_graphs_to_pp.py)) to compile all the plots into two PowerPoint presentations titled [torque_plots_by_angle.pptx](https://github.com/hadarasheri/Go2Project/blob/main/no_torque_plots_by_angle.pptx) and [no_torque_plots_by_angle.pptx](https://github.com/hadarasheri/Go2Project/blob/main/torque_plots_by_angle.pptx). The objective was to display the images side-by-side to facilitate the identification of underlying patterns.

By analyzing the motor data (torques) and the remaining metrics independently, we could not identify a clear common denominator across identical pull types within the torque-only graphs; however, there appeared to be discernable patterns within the non-torque datasets.

Nevertheless, a closer look at the torque data revealed that every pull consistently transitions through five distinct phases:

* Phase 1: The baseline torque values remain nearly static before any fluctuations begin.

* Phase 2: Torque values begin to exhibit distinct, noticeable changes.

* Phase 3: Torque values sharply drop and spike to extreme highs/lows.

* Phase 4: Torque values enter a repetitive pattern of consistent, rhythmic oscillations.

* Phase 5: Torque values return to near-static baselines, mirroring the state prior to the disturbance.

These variations in torque clearly map out the different stages of a leash pull: transitioning from a static baseline to intense disruptions that pinpoint the exact moment of the pull, followed by a structured, rhythmic pattern that reflects the robot's steps to restore its equilibrium, and finally returning to a stable state.

Based on these findings, we decided to leverage the torque data as a segmentation mechanism to partition each recorded pull file into these five distinct phases. This approach allows us to isolate the most relevant intervals and feed them into the machine learning model.


# Segmentation of Pull Data into Five Phases
We developed a script that successfully partitions each pull into its five constituent phases with high precision, based on the calculations detailed in the "Graph Segmentation" page.

The script is named [4parts_partition_majority.py](https://github.com/hadarasheri/Go2Project/blob/main/4parts_partition_majority.py). This naming convention persists because we initially did not intend to include Phase 1 as a distinct segment; however, we subsequently determined that treating it as its own standalone phase was more practical and accurate.


# Model Based on Phase 3 of the Pulls
We decided to focus on Phase 3, which likely indicates the exact moment of the leash pull, and build a Decision Tree classification model to predict the direction of a given pull.

Initially, we developed a script named [part3_extraction.py](https://github.com/hadarasheri/Go2Project/blob/main/part3_extraction.py) to isolate and extract only the metrics recorded during Phase 3, based on our graph segmentation algorithm. Following this, we explored two distinct approaches for training the Decision Tree:

### 1. Torque-Only Model
(Files corresponding to this approach are located in the [torque_model](https://github.com/hadarasheri/Go2Project/tree/main/torque_model) directory.)

We developed a script named [extract_features.py](https://github.com/hadarasheri/Go2Project/blob/main/torque_model/extract_features.py) that computes six statistical features for each motor torque signal within the Phase 3 interval: minimum, maximum, range, median, mean, and standard deviation. This computation is performed for every recorded pull. The script outputs a file named [features_phase3.csv](https://github.com/hadarasheri/Go2Project/blob/main/torque_model/features_phase3.csv), where each row represents a single pull and contains 6X12=72 features.

To evaluate our model, we initially created a custom test set saved in the [test_set](https://github.com/hadarasheri/Go2Project/tree/main/test_set) directory. This set consisted of 8 custom pulls - one for each horizontal direction - designed to analyze the model's behavior.

The machine learning model itself was implemented in [train_model.py](https://github.com/hadarasheri/Go2Project/blob/main/torque_model/train_model.py), where a Decision Tree was trained on our complete dataset. The resulting trained model was exported as a .pkl file. The hyperparameters of the learning algorithm were configured as follows:

DecisionTreeClassifier(

    max_depth=None,           # No limit on tree depth

    min_samples_split=5,      # Minimum of 5 samples required to split an internal node

    min_samples_leaf=2,       # Minimum of 2 samples required to be at a leaf node

    criterion='gini',         # Measure of node impurity (homogeneity of samples)

    random_state=42           # Random seed ensuring reproducibility

)


Prior to training, Z-score normalization was applied to each collected feature using the formula: z = (x - μ) / σ


Next, we evaluated the Decision Tree's performance on our custom test set using the script [test_model.py](https://github.com/hadarasheri/Go2Project/blob/main/torque_model/test_model.py). For each test pull, we extracted the 72 features, normalized them, and traversed the trained tree to reach a leaf node prediction. The model predicted the correct direction for only 1 out of the 8 pulls (the full results are visualized in [test_result.png](https://github.com/hadarasheri/Go2Project/blob/main/torque_model/test_results.png)).

![alt](https://github.com/hadarasheri/Go2Project/blob/main/torque_model/test_results.png)

In an attempt to debug and improve the model, we plotted the pulls from our custom test set. Visual inspection revealed that our test measurements were drastically different from the baseline pulls that the lab assistant had performed for the dataset (the two comparative plots are located in the test_set folder). From this, we realized that the current pulls were significantly stronger than ours.

Consequently, we decided to discard the custom test set and pivot to an 80/20 train/test split configuration using our main dataset. This was implemented in [train_and_test_model.py](https://github.com/hadarasheri/Go2Project/blob/main/torque_model/train_and_test_model.py). The model architecture and hyperparameters remained identical to the previous iteration; the only difference was the 80/20 data partitioning. As seen in [train_test_comparison.png](https://github.com/hadarasheri/Go2Project/blob/main/torque_model/train_test_comparison.png), the classification accuracy on the 20% test set was poor, yielding only 10.9%.

![alt](https://github.com/hadarasheri/Go2Project/blob/main/torque_model/train_test_comparison.png)

We had also compiled a separate directory named [strong_test_pull_torque](https://github.com/hadarasheri/Go2Project/tree/main/strong_test_pulls_torque) containing 8 stronger test pulls that better resembled the dataset's characteristics. However, seeing that the model failed to generalize well even on a validation split taken directly from the training dataset itself, we concluded there was no point in testing it against the strong pulls; the core issue lies within the model's performance itself.

### 2. All-Sensor Data Model
(Files corresponding to this approach are located in the [all_data_model](https://github.com/hadarasheri/Go2Project/tree/main/all_data_model) directory.)

We developed a script named [extract_all_features.py](https://github.com/hadarasheri/Go2Project/blob/main/all_data_model/extract_all_features.py) which operates similarly to extract_features.py, but computes the six statistical features for all recorded metrics (both torque and non-torque sensors). The resulting feature matrix was saved to [features_all_sensors.csv](https://github.com/hadarasheri/Go2Project/blob/main/all_data_model/features_all_sensors.csv).

For this model, we utilized the 80/20 train/test split approach from the outset, implementing it within [train_and_test_all_model.py](https://github.com/hadarasheri/Go2Project/blob/main/all_data_model/train_and_test_all_model.py). The model structure, configurations, and hyperparameters were identical to the torque-only model.

As documented in the corresponding [train_test_comparison.png](https://github.com/hadarasheri/Go2Project/blob/main/all_data_model/train_test_comparison.png) file for this approach, this model also failed to achieve satisfactory performance, yielding an accuracy of just 18.8% on the test set.

![alt](https://github.com/hadarasheri/Go2Project/blob/main/all_data_model/train_test_comparison.png)