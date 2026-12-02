---
layout: page
title: AI for Application
permalink: /research/ai-for-application/
description: Applied AI for industrial process systems and solar-thermal power plants.
nav: false
---

# AI for Application

The group applies modeling, monitoring, and control methods to industrial process systems and solar-thermal power plants. Our work spans run-to-run model predictive control of batch crystallization, model predictive control embedded directly in computational-fluid-dynamics reactor models, LSTM-based batch-process monitoring and fault-tolerant soft sensing, and thermodynamic modeling and predictive control of solar micro gas turbine systems with thermochemical energy storage. These end-to-end studies turn first-principles and data-driven models into reliable, real-time control of industrial and energy systems.

---

## A Fault-Tolerant Soft Sensor Algorithm Based on Long Short-Term Memory Network for Uneven Batch Process

**Yujun Liu, Dong Ni, Zongyi Wang** — *Processes, 2024*

In batch manufacturing, quality variables are usually measurable only offline, and uneven batch durations plus sensor failures complicate soft-sensor modeling. This work proposes a fault-tolerant soft sensor integrating **two LSTM networks** — one to model process variables and one to compensate for sensor failures using historical batch quality data — and introduces a method that converts quality variables into **process rates** to align uneven batch data. On simulated penicillin production the algorithm outperforms conventional methods, enabling precise endpoint detection and robust quality assurance.

![Key concept graph]({{ '/assets/img/research/2024-liu-fault-tolerant-soft-sensor.png' | relative_url }})

[View full text]({{ '/assets/pdf/2024-liu-fault-tolerant-soft-sensor.pdf' | relative_url }})

---

## Model Predictive Control of a Solar Power System with Microturbine and Thermochemical Energy Storage

**Gang Xiao, Jiamin Yang, Dong Ni** — *Industrial & Engineering Chemistry Research, 2022*

This work applies model predictive control to a solar power system in which a solar receiver and thermochemical energy storage replace the combustor in a microturbine Brayton cycle. A custom **multi-modeling strategy** built on the relationship between direct normal irradiance and system states, together with **feedback-correction mechanisms**, yields a multi-MPC (MMPC) for constrained multi-variable real-time control. The MMPC is more adaptable and reliable than PID and more accurate than single-linear-model MPC, and it further enables grid power-demand tracking that is technically unachievable with PID while keeping performance parameters near design values.

![Key concept graph]({{ '/assets/img/research/2022-xiao-mpc-solar-power.png' | relative_url }})

[View full text]({{ '/assets/pdf/2022-xiao-mpc-solar-power.pdf' | relative_url }})

---

## Thermodynamic Modelling and Real-Time Control Strategies of Solar Micro Gas Turbine System with Thermochemical Energy Storage

**Jiamin Yang, Gang Xiao, Mohsen Ghavami, Jafar Al-Zaili, Tianfeng Yang, Abdulnaser Sayma, Dong Ni** — *Journal of Cleaner Production, 2021*

Distributed solar gas turbine systems with thermal storage must overcome the intermittency and instability of solar irradiance. This paper develops and validates a **thermodynamic model of a 10 kWe solar-only micro gas turbine** coupled with cobalt-oxide-based thermochemical energy storage, and proposes **real-time control strategies** — power regulation, bypass regulation, and their combination — for stable operation and set-point tracing. Transient simulations show rotational speed and turbine outlet temperature can be held constant simultaneously, with outputs above 14 kWe, while the storage lets constant-temperature operation store up to 32% more energy and deliver 18–28 kWh more during daytime.

![Key concept graph]({{ '/assets/img/research/2021-yang-solar-micro-gas-turbine.png' | relative_url }})

[View full text]({{ '/assets/pdf/2021-yang-solar-micro-gas-turbine.pdf' | relative_url }})

---

## A Batch-Wise LSTM-Encoder Decoder Network for Batch Process Monitoring

**Jiayang Ren, Dong Ni** — *Chemical Engineering Research and Design, 2020*

Batch processes exhibit multiphase, nonlinear, and dynamic features that make fault detection difficult. This paper proposes a **batch-wise LSTM-encoder decoder network**: a multi-layer shrinking LSTM encoder slides through batch-wise time slices to capture both between-batch and within-batch dynamics and projects the input into a low-dimensional hidden state, which a symmetric decoder reconstructs. Monitoring uses H2 and SPE statistics with kernel-density-estimated control limits. On a penicillin-fermentation benchmark the method detects faults more effectively than autoencoder and MPCA baselines at comparable normal-condition robustness.

![Key concept graph]({{ '/assets/img/research/2020-ren-batchwise-lstm-monitoring.png' | relative_url }})

[View full text]({{ '/assets/pdf/2020-ren-batchwise-lstm-monitoring.pdf' | relative_url }})

---

## Model Predictive Control of a Steam Methane Reforming Reactor Described by a CFD Model

**Zhe Wu, Andres Aguirre, Anh Tran, Helen Durand, Dong Ni, Panagiotis D. Christofides** — *Industrial & Engineering Chemistry Research, 2017*

This work demonstrates, for the first time, a closed-loop system in which a **model predictive controller is embedded within a CFD model** of a steam-methane-reforming reactor. A data-driven discrete-time linear model derived from open-loop CFD results drives an MPC that enforces the maximum allowable outer tube wall temperature, with the MPC and its quadratic-programming solver encoded as user-defined functions inside ANSYS Fluent. Under a tube-side feed disturbance the CFD-based closed-loop MPC achieves faster set-point tracking and better disturbance rejection than classical PI control.

![Key concept graph]({{ '/assets/img/research/2017-wu-mpc-steam-methane-cfd.png' | relative_url }})

[View full text]({{ '/assets/pdf/2017-wu-mpc-steam-methane-cfd.pdf' | relative_url }})

---

## A Method for Handling Batch-to-Batch Parametric Drift Using Moving Horizon Estimation: Application to Run-to-Run MPC of Batch Crystallization

**Joseph Sang-Il Kwon, Michael Nayhouse, Gerassimos Orkoulas, Dong Ni, Panagiotis D. Christofides** — *Chemical Engineering Science, 2015*

Systematic drift in key parameters such as solubility degrades model-based control of batch processes. This paper develops a **run-to-run parameter estimation scheme grounded in moving-horizon estimation**, fitting a polynomial model of batch-to-batch drift from post-batch measurements over a moving window. The estimated parameters feed an in-batch model predictive controller that computes optimal jacket temperatures to drive the average crystal shape distribution to a set-point. On a kinetic Monte Carlo model of hen-egg-white lysozyme crystallization, the scheme tracks the set-point far more closely than double-EWMA-based MPC or nominal-model MPC under drift and measurement noise.

![Key concept graph]({{ '/assets/img/research/2015-kwon-mhe-batch-crystallization.png' | relative_url }})

[View full text]({{ '/assets/pdf/2015-kwon-mhe-batch-crystallization.pdf' | relative_url }})

---

## Run-to-Run-Based Model Predictive Control of Protein Crystal Shape in Batch Crystallization

**Joseph Sang-Il Kwon, Michael Nayhouse, Gerassimos Orkoulas, Dong Ni, Panagiotis D. Christofides** — *Industrial & Engineering Chemistry Research, 2015*

Protein crystal shape is central to pharmaceutical bioavailability, yet conventional MPC degrades under batch-to-batch drift and variability. This work proposes a **run-to-run-based MPC** that, after each batch, uses post-batch measurements of crystal shape, size, and number to re-estimate the MPC's process-model parameters via an off-line multivariable optimization, combining this with an exponentially weighted moving average correction for the remaining offset. On a kinetic Monte Carlo model of tetragonal hen-egg-white lysozyme crystallization, the desired shape distribution is reached in three batch runs versus 24 runs for EWMA-type constant supersaturation control.

![Key concept graph]({{ '/assets/img/research/2015-kwon-r2r-mpc-crystal-shape.png' | relative_url }})

[View full text]({{ '/assets/pdf/2015-kwon-r2r-mpc-crystal-shape.pdf' | relative_url }})

---

[← Back to Research]({{ '/research/' | relative_url }})
