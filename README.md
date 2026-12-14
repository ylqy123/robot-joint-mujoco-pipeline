# robot-joint-mujoco-pipeline

**SolidWorks → URDF → MuJoCo & Pinocchio Robot Joint Module Dynamics Simulation and Motor T-N Load Spectrum Evaluation**
基于 SolidWorks → URDF → MuJoCo + Pinocchio 的机器人关节模组动力学仿真与电机 T-N 载荷谱评估。

## Project Overview

This repository builds a closed-loop mechanical-to-dynamics verification pipeline for robotic joint / 3-DOF arm modules:

1. **Mechanical Design & URDF Export (W1)**:
   - SolidWorks 3-DOF robotic arm / joint module assembly with 6061-T6 aluminum mass properties (`cad/solidworks/`)
   - `solidworks_urdf_exporter` URDF package generation with inertial tensor cross-check (`urdf/`)
   - Initial `MuJoCo` loading, collision envelope check, and hand-calculated static torque validation (`< 2%` error) (`mjcf/`, `sim/`)
2. **Dynamics Modeling & Closed-Loop Control (W4)**:
   - `MuJoCo` PD joint-space trajectory tracking benchmark (`sim/pd_control/`)
   - `Pinocchio` RNEA inverse dynamics + gravity/Coriolis feedforward Computed Torque Control (CTC) coupled with `MuJoCo` (`sim/pinocchio_ctc/`)
   - Quantitative end-effector RMSE comparison: Pure PD vs. Pinocchio CTC
3. **Motor Sizing & Mechanical Sensitivity Analysis (W4)**:
   - Joint Torque–Speed (T–N) operating envelope scatter plot, peak torque, RMS continuous torque, and peak power check (`analysis/tn_spectrum/`)
   - Link & payload mass perturbation (`±15%`) sensitivity analysis for structural lightweighting priorities (`analysis/mass_sensitivity/`)

## Repository Structure

```text
robot-joint-mujoco-pipeline/
├── cad/
│   └── solidworks/          # 3-DOF arm / joint module SolidWorks assembly
├── urdf/
│   └── meshes/              # Exported URDF XML & visual/collision meshes
├── mjcf/                    # MuJoCo scene XMLs, actuator & friction parameters
├── sim/
│   ├── pd_control/          # PD position trajectory tracking scripts
│   └── pinocchio_ctc/       # Pinocchio RNEA + MuJoCo CTC coupled simulation
├── analysis/
│   ├── tn_spectrum/         # Motor Torque-Speed (T-N) envelope & RMS sizing
│   └── mass_sensitivity/    # ±15% mass & payload perturbation scripts
├── data/                    # Joint telemetry & torque-speed CSV logs
├── docs/
│   ├── figures/             # T-N envelopes, RMSE charts, MuJoCo GIFs
│   └── reports/             # Portfolio 2 summary PDF
├── requirements.txt
└── README.md
```

## Quickstart

```bash
# Create dedicated conda environment (Day 6+)
conda create -n robot-sim python=3.11 -y
conda activate robot-sim
pip install -r requirements.txt
```

## Milestone Tracker

- [x] Day 1: Repository skeleton & environment setup
- [ ] Day 5–6: SolidWorks → URDF export, inertia verification & MuJoCo static torque check
- [ ] Day 22: `MuJoCo` & `mujoco_menagerie` teardown + PD trajectory tracking
- [ ] Day 23: `Pinocchio` RNEA + `MuJoCo` Computed Torque Control (CTC)
- [ ] Day 24–25: Motor T-N load spectrum, ±15% mass sensitivity & Portfolio 2 release
