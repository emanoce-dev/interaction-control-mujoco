\# interaction-control-mujoco



Interaction and impedance control of robot manipulators in MuJoCo — from a planar 2R to a 7-DoF Panda.



\## Motivation



This project extends my bachelor's thesis (\*Physical interaction control of robot manipulators\*, University of Naples Federico II), where four interaction control laws were compared in MATLAB/Simulink on a planar 2R arm polishing an elastically compliant wall. The goal is to port the study to Python and MuJoCo, validate it against the thesis results, and then scale it to a 7-DoF Franka Emika Panda.



\## Control laws



1\. PD control with gravity compensation in task space

2\. Force feedback

3\. Model-based impedance control

4\. Impedance control with feedback linearization



\## Roadmap



\- \[ ] Phase 1 — Planar 2R in MuJoCo, validated against the thesis results

\- \[ ] Phase 2 — The four control laws as interchangeable modules

\- \[ ] Phase 3 — 7-DoF Franka Panda (6D task space, redundancy)

\- \[ ] Phase 4 — Polishing on flat and curved surfaces

\- \[ ] Phase 5 — Results, plots and technical report



\## Reference



B. Siciliano, L. Villani et al., \*Foundations of Robotics\*, 2025 — Chapter 10, Force Control.

