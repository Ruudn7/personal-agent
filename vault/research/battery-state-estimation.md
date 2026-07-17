---
tags: [research, batteries, ai, deep-learning]
date_created: 2026-07-17
date_updated: 2026-07-17
sources: ["CV - Ryan Ahmed.docx"]
---

# Battery State Estimation

The core research thread of [[me/role]], running from 2011 to now. Question underneath
all of it: how do you know what is happening inside a battery you cannot open, from
voltage and current at the terminals.

## The arc

Three eras, and the through-line is the same problem attacked with better tools:

1. **Model-based and filters (2011-2018).** Equivalent circuit and reduced-order
   electrochemical models, Kalman variants, smooth variable structure filters with
   [[people/daniel-mercer]]. Two Part I/II papers in IEEE JESTPE (2014) on aged battery
   SOC are the foundation.
2. **Classical deep learning (2018-2023).** LSTM networks for SOC estimation (IEEE
   TIE 2018, with [[people/thomas-reeves]] and [[people/laura-bianchi]]). Neural nets
   applied to EIS data.
3. **Transformers (2023-now).** Inverted transformers (iTransformer) for SOX,
   attention-based lightweight SOC models, transformer sensor fusion for autonomous
   vehicles. Currently the most active line.

## Adjacent threads

- **Fault detection and diagnosis.** Engines, electro-hydrostatic actuators, PMSM
  inter-turn short circuits, battery sensor faults. Same estimation toolkit, different
  target.
- **Perception and autonomous driving.** Camera-LiDAR fusion, fisheye traffic
  monitoring, V2I cooperative perception. Mostly with [[people/laura-bianchi]], grounded in
  the [[business/general-motors]] years.
- **Second-life batteries.** SOH/SOP for stationary applications, under review at
  Applied Energy (2025).

## Numbers

69 lifetime publications, 37 since the tenure-track appointment (22 journal, 15
conference), 12 of those independent. 5 under review. 2653 citations, h-index 20.
Best Paper: IEEE TIE (2018), IEEE iTEC (2012).

## Where it shows up

Feeds [[projects/battery-workforce-challenge]] and the graduate course MECH ENG 754.
Institutional home is [[business/cmht]].
