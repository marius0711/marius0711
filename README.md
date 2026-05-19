# Marius Zepf

M.Eng. Business Engineering · B.Eng. Mechatronics · Berlin

I build simulation and signal processing projects at the intersection of physics and software — sensor fusion, numerical methods, and biomedical signal analysis. My thesis was in structural acoustics (vibration measurement, FFT-based fault detection), which is where my interest in physical systems meets data.

Currently building a robotics sensing portfolio and exploring MedTech applications of IMU-based motion analysis.

---

## Sensing & Robotics

**[imu-kalman-filter](https://github.com/marius0711/imu-kalman-filter)** — IMU signal processing pipeline from raw sensor data to orientation estimate. Implements overlapping Allan deviation for noise characterization (ARW + bias instability), a complementary filter as baseline, and a 7-state Extended Kalman Filter with quaternion representation. Noise parameters derived from physics, not manual tuning. RMSE 0.15° on a 20s pitch sweep.

**[ros2-imu-fusion](https://github.com/marius0711/ros2-imu-fusion)** — The EKF from above packaged as a production ROS2 node. Publishes orientation as `PoseWithCovarianceStamped` with full covariance, bias estimates as `Vector3Stamped`. 17/17 tests via sys.modules mock — no ROS2 runtime required to run the test suite. Live verified on a real topic stream.

**[sensor-calibration](https://github.com/marius0711/sensor-calibration)** — Six-position accelerometer calibration pipeline. Recovers bias and scale factors from static gravity-aligned measurements, estimates parameter uncertainty via Jacobian covariance (`Cov(p) ≈ σ²(JᵀJ)⁻¹`), and produces a before/after diagnostic plot. Calibration output feeds directly into the EKF above as bias prior and noise matrix initialization. 34/34 tests.

---

## Numerical Simulation

**[sph-fluid-simulation](https://github.com/marius0711/sph-fluid-simulation)** — Smoothed Particle Hydrodynamics solver in Python with real-time Pygame rendering and spatial hashing for O(n) neighbor search. The same SPH kernel formulation underlies blood flow simulations in computational hemodynamics.

**[n-body-simulation](https://github.com/marius0711/n-body-simulation)** — Gravitational N-body integrator progressing from forward Euler through RK4. Demonstrates how integrator choice affects energy conservation over long time horizons — a core concern in any long-running physical simulation.

---

## Side Project

**[surgical-sim](https://github.com/marius0711/surgical-sim)** — Physics-based FEM simulation of biological tissue under mechanical load, built with FEniCSx/DOLFINx. Implements Neo-Hookean muscle tissue, Holzapfel-Ogden anisotropic fiber reinforcement, and an orthotropic cortical bone model. Von Mises stress fields exported to ParaView (XDMF). Long-term direction: digital twin for surgical procedures including cutting mechanics via Cohesive Zone Model and CT-based patient-specific geometry. Personal project, ongoing.

---

## Background

The three sensing projects form an architectural chain: calibration parameters inform EKF priors, the EKF runs inside the ROS2 node. This mirrors how production robotics systems are actually structured.

My MedTech interest is grounded in prior work at a Berlin-based MedTech startup (AI-assisted radiology QA) and extends naturally into the IMU domain: gait analysis, fall detection, and wearable motion classification are all downstream applications of calibrated IMU pipelines.

Structural acoustics thesis: vibration signal analysis on rotating machinery, FFT-based bearing fault detection — the same signal processing foundations that appear in DSP-based medical devices and industrial condition monitoring. Prior industry background in E/E systems integration at an international automotive concern.

---

## Stack

Python · NumPy · SciPy · FEniCSx · ROS2 · pytest · matplotlib · Git

Also: Kubernetes, Go (operator pattern) — from a separate cloud infrastructure sprint.

---

*All projects use synthetic data with injected ground-truth errors for validation — because knowing the exact answer is the only way to write a test that means something.*
