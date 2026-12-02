---
layout: page
title: AI for Optimization
permalink: /research/ai-for-optimization/
description: AI and optimization methods for optimal decision-making, aiming, and operation.
nav: false
---

# AI for Optimization

The group develops AI and optimization methods for optimal decision-making in concentrating solar power (CSP) systems, with a strong focus on heliostat-field aiming. Our approaches span genetic algorithms, reinforcement learning, swarm intelligence, deep-learning-as-optimizer, and model predictive control, delivering real-time optimal aiming and operation strategies at orders-of-magnitude lower computational cost than classical solvers.

---

## Real-Time Optimization of Heliostat Field Aiming Strategy via an Improved Swarm Intelligence Algorithm (IUPSO)

**Yi'an Wang, Zhe Wu, Dong Ni** — *Applied Sciences, 2024*

Conventional heliostat-aiming optimizers are too costly for real-time use on large fields under varying cloud shadowing. This work introduces an efficient **meta-heuristic real-time optimization** that frames the problem to capture the operational continuity of each heliostat, exploiting this continuity to streamline the solution process and minimize redundant calculation. Tested in a simulation environment with a heliostat field, cylindrical receiver, and cloud-movement model, the improved swarm-intelligence algorithm delivers higher intercept efficiency, improved robustness, and reduced optimization time in more complex scenes.

![Key concept graph]({{ '/assets/img/research/2024-wang-heliostat-iupso.png' | relative_url }})

[View full text]({{ '/assets/pdf/2024-wang-heliostat-iupso.pdf' | relative_url }})

---

## A Method for Real-Time Optimal Heliostat Aiming Strategy Generation via Deep Learning

**Sipei Wu, Dong Ni** — *Engineering Applications of Artificial Intelligence, 2023*

Optimal aiming is essential for solar power tower efficiency, but high calculation complexity prevents existing optimizers from solving the problem in real time. This work proposes a **deep-learning method for real-time optimal aiming**: first a two-stage scheme trains neural networks on genetic-algorithm benchmark solutions, then an **end-to-end model** that does not need GA solutions for training is developed, along with a robust end-to-end variant using randomly sampled flux maps. The models match GA performance with two orders of magnitude less computation time, and the end-to-end model generalizes substantially better than the pure data-driven two-stage model.

![Key concept graph]({{ '/assets/img/research/2023-wu-heliostat-aiming-deep-learning.png' | relative_url }})

[View full text]({{ '/assets/pdf/2023-wu-heliostat-aiming-deep-learning.pdf' | relative_url }})

---

## A Model Predictive Control Approach for Heliostat Field Power Regulatory Aiming Strategy under Varying Cloud Shadowing Conditions

**Ruidi Zhu, Dong Ni** — *Energies, 2023*

Cloud shadows make each heliostat receive varying irradiance, so fixed aiming strategies cannot guarantee solar concentrating performance. This work proposes a **model predictive control (MPC) approach for power-regulatory aiming** that integrates real-time and forecast shadowing conditions into the solar concentration model with feedback compensation. Allowable flux density is treated as soft constraints and heliostat aiming-angle adjustment limits as hard constraints, and the aiming optimization is solved with particle swarm optimization. On a Noor III-like field sector across shadow-passing scenarios, the method effectively regulates the total concentrated solar flux on the central receiver.

![Key concept graph]({{ '/assets/img/research/2023-zhu-mpc-heliostat-cloud.png' | relative_url }})

[View full text]({{ '/assets/pdf/2023-zhu-mpc-heliostat-cloud.pdf' | relative_url }})

---

## Real-Time Heliostat Field Aiming Strategy Optimization Based on Reinforcement Learning

**Zhichen Zeng, Dong Ni, Gang Xiao** — *Applied Energy, 2022*

Real-time heliostat aiming is a large-scale combinatorial optimization that existing methods cannot solve quickly enough for ultra-large fields. This work reformulates the aiming optimization as a **reinforcement-learning problem**, letting the learned policy inherit knowledge across sequentially similar problems instead of solving each from scratch. Validated on a Crescent Dunes-like solar power tower under cloud shadowing, the method achieves better or comparable aiming strategies to heuristic optimization with an order of magnitude less computation time, scaling to problems with over 10,000 decision variables.

![Key concept graph]({{ '/assets/img/research/2022-zeng-rl-heliostat-aiming.png' | relative_url }})

[View full text]({{ '/assets/pdf/2022-zeng-rl-heliostat-aiming.pdf' | relative_url }})

---

## Heliostat Field Aiming Strategy Optimization with Post-Installation Calibration

**Ruidi Zhu, Dong Ni, Tianfeng Yang, Jiamin Yang, Jinli Chen, Gang Xiao** — *Applied Thermal Engineering, 2022*

Installed heliostats deviate from their design specifications, distorting focus spots and threatening receiver safety and efficiency. This paper couples **post-installation calibration** with aiming optimization: heliostat facet parameters are identified by matching Monte Carlo ray-tracing flux distributions against photographed spot images, then fed into an aiming model that balances utilized solar power and flux uniformity. A genetic algorithm solves the resulting non-linear identification and aiming problems, and simulations on the Zhejiang University field show up to a 20% increase in utilized solar power.

![Key concept graph]({{ '/assets/img/research/2022-zhu-heliostat-post-installation.png' | relative_url }})

[View full text]({{ '/assets/pdf/2022-zhu-heliostat-post-installation.pdf' | relative_url }})

---

## Harvesting Optimal Operation Strategies from Historical Data for Solar Thermal Power Plants Using Reinforcement Learning

**Zhichen Zeng, Dong Ni** — *SolarPACES 2020*

Optimizing how concentrating solar power plants are operated under fluctuating irradiation is challenging because expert rules and mechanism-based models are often too coarse. This work harvests optimal operation strategies directly from historical plant data: key operating variables are extracted through **data mining**, each day is framed as a batch Markov decision process, and a **Deep Q-Network** learns the optimal policy for the solar field, receiver, thermal storage, and power block. On a 10 MW central-tower plant the method substantially improves daily power generation.

![Key concept graph]({{ '/assets/img/research/2020-zeng-rl-csp-operation.png' | relative_url }})

[View full text]({{ '/assets/pdf/2020-zeng-rl-csp-operation.pdf' | relative_url }})

---

## Post-Installation Heliostat Field Aiming Strategy Optimization Based on Heliostat Flux Distribution Measurements

**Ruidi Zhu, Dong Ni, Tianfeng Yang, Jiamin Yang, Jinli Chen, Gang Xiao** — *SolarPACES 2019*

The optical properties of installed heliostats often differ from design specifications, degrading field optical performance. This paper develops a systematic post-installation approach that identifies each heliostat's **effective focal length and orientation angles** by matching measured calibration spot images against Monte Carlo ray-tracing simulations, solved with an adaptive genetic algorithm. The identified parameters then drive a 0-1 programming aiming optimization that keeps spillage power within safe limits while maximizing absorbed energy, with simulations and field experiments showing clear gains over design-parameter aiming.

![Key concept graph]({{ '/assets/img/research/2019-zhu-post-installation-aiming.png' | relative_url }})

[View full text]({{ '/assets/pdf/2019-zhu-post-installation-aiming.pdf' | relative_url }})

---

[← Back to Research]({{ '/research/' | relative_url }})
