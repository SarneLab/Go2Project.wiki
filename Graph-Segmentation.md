# Goal

Our goal is to develop an algorithm capable of partitioning a given data graph into five distinct phases:

Phase 1: Baseline torque values remain stable before fluctuations begin.

Phase 2: Torque values begin to exhibit distinct, noticeable changes.

Phase 3: Torque values sharply drop and spike to extreme high/low values.

Phase 4: Torque values enter a repetitive pattern of consistent, rhythmic oscillations.

Phase 5: Torque values return to near-static baselines, mirroring the pre-disturbance state.

Assuming all five phases occur in every trial, we attempted to segment the graph using the data extracted from the CSV file.

Note: Effectively, this task consists of identifying the starting point of each phase (the transition points). Assuming all five stages always take place, a transition point can be identified either by detecting that we have left the previous phase (a condition that strictly holds true for the previous phase is no longer met) or by detecting that we have entered the subsequent phase (identifying a condition that only occurs in the next phase). It is perfectly acceptable to alternate between these two approaches across different transition boundaries.



# Methodology Overview
We attempted to analyze each motor torque signal individually, determining the onset of each phase based on the calculations described below.

Notes:
* To approximate the start of each phase for a given torque signal, we implemented a sliding window approach. Initially, we defined a default parameter named `window_size` set to 40 frames, which can be easily adjusted. Across the different phases, we utilized adaptive window sizes scaled proportionally to the baseline window using functions such as `max(8, window_size // 6)`. Consequently, adjusting the core `window_size` automatically scales all phase-specific windows.
* We explicitly opted for fixed-size windows rather than durations relative to the total length of the pull. This choice was driven by physical phenomena that transpire over a constant duration regardless of whether the overall pull is long or short. For instance, the sharp spikes in data at the onset of Phase 3 occur rapidly in both short and long pulls. Had we defined the window size as a percentage of the total pull duration, we risked missing critical, localized events in longer trials.
* We focused heavily on the sliding window technique because we anticipated it would more effectively capture sustained trends in the torque values while filtering out transient fluctuations. We reasoned that if we were to sample only at fixed intervals every X milliseconds, we might overlook a subtle onset of a transition or, conversely, misidentify a brief burst of signal noise as a phase boundary. However, alternative approaches were not tested, and it remains possible that they could yield viable results.


## Phase 1: Initial Baseline
Onset: Starts at the very beginning of the data sequence (t=0).


## Phase 2: Onset of Deviation
To determine the starting point of Phase 2 for each torque signal, we established its baseline values based on the mean of the first 8% of the data. We then applied a sliding window of 8 samples (`max(8, window_size // 6)`) across the remaining data, analyzing each window to detect a sustained deviation from the baseline.

Notes on Baseline Selection:
* The 8% threshold was chosen after observing multiple data samples, which showed that the first 8% provides a sufficiently long window to capture the stable behavior of the signal without extending into the actual onset of the perturbation.
* Because the total duration of each trial varies significantly (ranging from 6 to 16 seconds), the absolute duration of this 8% baseline varies from file to file. For this reason, we utilized a relative percentage rather than a fixed time interval. Initially, we tested a larger percentage, which led to inaccurate phase boundaries. As part of our optimization process, we arbitrarily reduced the baseline to 8% and observed a significant improvement in accuracy. We assume that a larger percentage inadvertently clipped the beginning of Phase 2 in shorter trials, whereas a smaller percentage would be overly sensitive to signal noise.

We defined a sustained deviation using a two-step validation process:

**Step 1:**

For each sliding window, we computed the Mean Absolute Deviation (MAD) of the window's elements relative to the baseline mean and checked whether it exceeded a dynamic threshold. If it did not, the algorithm proceeded to evaluate the next window.

The threshold was defined as the maximum value among:
1. The standard deviation of the baseline values multiplied by 1.8.
2. The Median Absolute Deviation (MAD) of the baseline values multiplied by 2.5 (which serves as a robust alternative to standard deviation, offering higher resilience to outliers since it is calculated using the median rather than the mean).
3. A constant floor of 0.1 (to handle edge cases and flat signals).

**Step 2:**

If a window successfully passed the threshold criteria, it was flagged as "suspected." To ensure this was a true transition rather than a temporary spike, we split the 8-sample window into two equal halves (4 samples each). We then calculated the mean absolute deviation from the baseline mean for each half independently.

If the deviation of the second half was at least 15% greater than that of the first half, it confirmed that the divergence from the baseline was magnifying over time (rather than being a localized outlier). Only then did the algorithm log the onset of Phase 2.

Notes on Phase 2 Logic:
* The window size of 8 samples was determined via trial and error. It is large enough to capture a sustained trend and is an even number that splits perfectly into two, yet small enough not to overshoot the exact start of the transition.
* We searched for a general magnitude of change rather than a strict directional increase or decrease, as visual inspection of the graphs showed that some torque values drifted upward during Phase 2 while others dropped.
* This two-step verification directly targets sustained trends to capture stable state transitions while discarding momentary sensor noise or isolated fluctuations.


## Phase 3: Abrupt Disruption (Pull Onset)

To identify the beginning of Phase 3, we continued scanning the signal using a smaller sliding window of 4 samples (`max(4, window\_size // 12)`). We computed a localized gradient for each point and selected the steepest gradient that was immediately followed by extreme signal activity.

**Gradient and Volatility Calculations:**

For each data point, the gradient magnitude is calculated as the absolute difference between the mean torque of the window immediately preceding the point and the mean torque of the window immediately following it.

For every point, the algorithm checks for extreme volatility in the immediate aftermath. Specifically, it examines the two subsequent windows following the point: if the maximum absolute deviation from the baseline mean within these windows is at least 3 times greater than the baseline standard deviation, the point is flagged and saved.

From all the flagged points that met the extreme activity criteria, we isolated the point exhibiting the global maximum gradient (the steepest slope where the difference between consecutive window means is maximized, representing the sharpest state transition). This exact point is logged as the onset of Phase 3.

Notes on Phase 3 Logic:
* To prevent false positives from boundary noise, the search range for Phase 3's onset is strictly bounded. The search begins at the maximum between 10 samples after the start of Phase 2 and the 20% mark of the total sequence length. It terminates at the minimum between the 80% mark of the sequence and the end of the data minus the window size.
* The window size was deliberately reduced to 4 samples to maximize the algorithm's sensitivity to rapid, high-frequency signal changes.
* Visual inspection of the data revealed that while the onset of Phase 3 is characterized by a dramatic and sudden jump in torque values, this transition point does not necessarily coincide with the absolute maximum or minimum peaks of the signal. In most trials, these extreme global extrema occur near the middle of Phase 3 rather than at its boundary. Consequently, the algorithm explicitly targets the maximum rate of change (gradient) rather than searching for peak amplitudes.


## Phase 4: Rhythmic Stabilization (Attenuating Oscillations)
To detect the onset of Phase 4, we evaluated three criteria using a sliding window of 6 samples (`max(6, window_size // 8)`):
1. Signal Activity: Ensuring the torque signal is still active and has not yet fully decayed.
2. Post-Peak Attenuation: Ensuring the torque has subsided from its absolute maximum spikes.
3. Patterned Behavior: Ensuring the torque exhibits stable, rhythmic behavior (measured via the Coefficient of Variation, which determines if the fluctuations are stable around a local mean).

**Workflow and Parameter Estimation:**

The algorithm first scans a localized window of 40 samples following the onset of Phase 3 to pinpoint the absolute peak amplitude (the maximum absolute deviation from the baseline mean). The sliding window search for Phase 4 initiates only after this peak is cleared.

For each sliding window, three statistical parameters are computed:
1. Mean Deviation: The absolute deviation from the baseline mean is calculated for each of the 6 samples in the window, and their average is computed.
2. Standard Deviation of Deviations: The standard deviation of these absolute deviations within the current window.
3. Coefficient of Variation (CV): Calculated as the Standard Deviation of Deviations / Mean Deviation. This normalized metric is critical, as it serves as the primary mathematical indicator of whether the signal's behavior is chaotic or structurally patterned.

A window is logged as the starting point of Phase 4 only if it concurrently satisfies all three of the following conditions:
1. Signal Activity Check: The window's Mean Deviation must be at least twice the baseline standard deviation. This guarantees that the system has not yet settled into the resting state of Phase 5.
2. Post-Peak Check: The window's Mean Deviation must be less than 80% of the peak deviation identified earlier. This ensures that the severe volatility characteristic of Phase 3 has concluded.
3. Patterned Behavior Check: The Coefficient of Variation (CV) must be less than 0.4. This low variation confirms that the signal has transitioned from chaotic spikes into a highly predictable, rhythmic pattern.

If no sliding window satisfies all three criteria before the signal terminates, the onset of Phase 4 is hardcoded by default to 20 samples past the detected peak point.


## Phase 5: Return to Steady State (Resting Phase)
To identify the onset of Phase 5, we continued our analysis using a smaller sliding window of 3 samples (`max(3, window\_size // 15)`), monitoring the torque values to detect the exact moment when the signal's rate of change drops significantly compared to its behavior in the preceding phases.

The algorithm isolates a search interval that begins at the detected onset of Phase 4 (ensuring it is past at least the 50% mark of the total sequence length) and extends to the very end of the data file.

Within this targeted search range, two primary metrics are calculated:
1. Local Gradient: Computed for each data point as the absolute difference between the mean torque of the window immediately preceding the point and the mean torque of the window immediately following it (employing the same formula as Phase 3, but optimized with the smaller window size).
2. Active Gradient Baseline: To model the typical activity level of Phase 4, the algorithm extracts the 70th percentile of the gradients within the first third of the search interval. This segment safely captures the core of Phase 4 where the signal is still physically active.

Dynamic Thresholding: The adaptive attenuation threshold is defined as 30% (0.3) of the Active Gradient Baseline.

The algorithm then parses the search interval to locate the first consecutive sequence of samples where the localized gradient drops and remains below the calculated threshold. This signifies that the signal's volatility has decayed to less than 30% of Phase 4's characteristic baseline activity.

To prevent transient drops or brief fluctuations from prematurely triggering a phase change, the required consecutive sequence length must equal the maximum between 3 samples and 5% of the total search interval length.

The starting index of this validated, sustained sequence is officially logged as the onset of Phase 5.

Notes on Phase 5 Logic:
* Visual analysis of the datasets clearly indicated that following a physical pull disruption, the robot's torque values do not necessarily return to their exact pre-pull numeric baselines. Due to changes in the robot's final posture or localized balance adjustments, the signal often stabilizes at a new steady-state value. Consequently, the defining mathematical characteristic of Phase 5 is the asymptotic stability (near-zero rate of change) of the signal rather than its absolute amplitude.


## Final Aggregation (Multi-Signal Consensus)
Finally, after partitioning each individual torque signal into its five respective phases, we computed the median value across all signal-specific estimations for each phase boundary. (The median was favored over the mean to filter out extreme localized noise and outliers.)

**Detailed Aggregation Methodology:**

For each of the 12 motor torque signals, the algorithm independently computed the estimated starting point for each of the five phases using the methods described above. Consequently, each torque signal yielded five discrete indices—one for each phase transition.

To fuse these individual estimations into a single, cohesive timeline for the entire trial, we determined the global starting point of each phase by calculating the median index of that specific transition point across all 12 motors. Utilizing the median rather than the arithmetic mean provides robust statistical resilience against anomalous spikes or localized tracking failures in an individual motor. This majority-consensus approach ensures that the resulting phase boundaries stably and accurately reflect the structural behavior of the system as a whole.


## Results
Based on the evaluation of the algorithm across 8 sample graphs, we determined that the pipeline successfully identifies Phases 1, 2, 4, and 5 with near-perfect accuracy (exhibiting minor deviations of approximately ~0.1 seconds from the visually inspected ground truth).

However, the algorithm consistently misclassifies Phase 3, logging its onset belatedly—typically detecting the transition near the midpoint of the third phase rather than at its actual true beginning.

# Optimization
To address the latency in Phase 3 detection, we modified the aggregation logic. Rather than taking the median of the estimated starting points across all torque signals, we configured the algorithm to select the earliest detected onset (the minimum index) among them. The rationale behind this adjustment is that individual motor torques spike at slightly different timestamps, whereas the structural chaos of the physical pull officially begins the moment the very first motor registers a disruption.

The optimized algorithm successfully resolves the detection lag, identifying the onset of Phase 3 with the same near-perfect accuracy as the other phases (demonstrating minor deviations of approximately ~0.1 seconds from the visually inspected ground truth).