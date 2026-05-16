# Stochastic Modeling of Volume Conduction in Prefrontal EEG for Low-Latency 3D Drone Actuation — Interactive Simulator

This repository contains the interactive, real-time cyber-physical simulator demonstrating the Aero-Neural BCI framework. The system translates stochastic prefrontal EEG/EOG potentials into discrete semantic commands to actuate a 6-Degrees-of-Freedom (6-DOF) quadcopter UAV while running a high-frequency (400 Hz) inner stability loop.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/19661f06-3420-4afe-9858-55cac3970d28" />


## 🚀 Live Demo
https://magnificent-capybara-721146.netlify.app/

## 🛠️ Cyber-Physical Architecture

The simulator models the four-layer execution chain detailed in the primary manuscript:
1. **Layer 1: Biophysical Interface**: Simulates continuous multivariate scalp potentials $\Phi(r,t)$ featuring active $AF7/AF8$ channels alongside voluntary ocular blink transients.
2. **Layer 2: Feature Interpretation Layer**: Executes a cascaded 5th-order digital Butterworth filter proxy ($1\text{--}25$ Hz) and a rolling Z-score statistical normalizer over a 256-sample sliding window to enforce demographic threshold invariance ($\tau = 140\ \mu\text{V}$).
3. **Layer 3: Asynchronous Communication**: Models transport-layer network latency variations ($\Delta L$) using a skewed Pareto distribution over a stateless UDP/IP stream model.
4. **Layer 4: Kinematic Execution**: Resolves non-linear Newton-Euler equations of motion in real time, leveraging a multi-variable MIMO PID attitude control loop alongside an **Active-Hover mechanism** ($T = \frac{mg}{\cos\phi \cos\theta}$) to reject disturbances during cognitive rest windows.

## 💻 Key Features Covered
* **Real-time Signal Visualization**: Live rendering of raw vs. filtered prefrontal signals.
* **Closed-Loop Attitude Indicator**: Visualizes instantaneous roll ($\phi$), pitch ($\theta$), and yaw ($\psi$) dynamics.
* **Watchdog Fail-Safe**: Simulates an automated `AutoLand()` trigger upon command timeout anomalies ($>500$ ms).
* **Demographic Box Tables**: Fully integrated data views aligning with verified experimental cohorts.

## 📦 Local Installation and Deployment

No complex builds or dependencies are required. The entire simulator is packaged as a high-performance, single-file frontend block.

1. Clone the repository:
   ```bash
   git clone [https://github.com/your-username/bci-uav-simulator.git](https://github.com/your-username/bci-uav-simulator.git)
