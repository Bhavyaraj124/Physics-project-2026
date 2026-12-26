# Elastic Energy Storage in Spring-Driven Jumping Robots
An interactive, single-file HTML5 physics simulation based on **"Elastic energy storage of spring-driven jumping robots"** by John Lo and Ben Parslew ([arXiv:2311.02188](https://arxiv.org/abs/2311.02188)).

This project models the virtual-work mechanics of a symmetrical four-bar **rhomboidal linkage** jumping robot, demonstrating how combining vertical and horizontal diagonal springs flattens the force-displacement curve to approach ideal constant-force energy storage.

## Live Simulation
Try the interactive simulation directly in your browser:  
**[https://bhavyaraj124.github.io/Physics-project-2026/](https://bhavyaraj124.github.io/Physics-project-2026/)**

## Physics & Mathematical Model

For a four-bar rhomboidal linkage with link length $L$, characteristic length $d = 2L$, and knee angle $\theta$:

- **Vertical Displacement:** $y(\theta) = 2L\big(\sin(\theta_{\text{ini}}/2) - \sin(\theta/2)\big)$
- **Horizontal Extension:** $\Delta w(\theta) = 2L\big(\cos(\theta/2) - \cos(\theta_{\text{ini}}/2)\big)$
- **Restoring Forces (via Virtual Work, $F_c = dU/dy$):**
  - **Vertical Spring ($B$–$F$):** $F_{c,v} = k_v y$
  - **Horizontal Diagonal Spring ($A$–$D$):** $F_{c,h} = k_h \Delta w \tan(\theta/2)$
  - **Rotational Knee Springs ($A, D$):** $F_{c,r} = \dfrac{2 k_r (\theta_{\text{ini}} - \theta)}{L \cos(\theta/2)}$
- **Energy Verification:** Stored elastic potential energy is computed both analytically ($U_{\text{exact}}$) and numerically ($\int F_c\,dy$) to verify energy conservation error $< 0.1\%$.
- **Jump Height:** $H = \dfrac{E_{\text{PE}}}{m g}$, normalized against the ideal constant-force limit ($\eta = \dfrac{E_{\text{PE}}}{F_{\max} \cdot d}$).

## Features
- **5 Spring Configurations:** Linear Baseline, Horizontal Diagonal (softening), Rotational Knee Springs, Dual-Diagonal Optimal (50–80%+ jump height gain), and Custom Mode.
- **Real-Time 2D Canvas:** 60fps charge-and-launch animation, dynamic camera tracking, heat-map spring tension rendering, force vector overlays, and Side-by-Side Race Mode.
- **Interactive Telemetry:** Live normalized Force-Displacement ($F/F_{\max}$ vs. $y/d$) graph with curve scrubbing and highlighted bonus energy gain over the linear baseline.
- **Presentation & Report Tools:** Built-in 4-step Guided Demo Mode, collapsible equations drawer, and CSV data export.

## How to Run Locally
No build tools or server required:

1. Clone the repository:
   ```bash
   git clone [https://github.com/Bhavyaraj124/Physics-project-2026.git](https://github.com/Bhavyaraj124/Physics-project-2026.git)
   cd Physics-project-2026
