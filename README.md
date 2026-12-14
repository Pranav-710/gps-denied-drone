# GPS-denied drone

Research notes and reading material for my ongoing faculty-guided drone project at SVNIT. The focus is on understanding how a drone can estimate its position and orientation when GPS is unavailable, using cameras, inertial measurements and onboard computing.

## Current work

I'm currently working on manual flight and altitude hold. The immediate goal is to get stable pilot-controlled flight and maintain a commanded altitude before moving on to GPS-independent position estimation and autonomous navigation.

- Manual flight and flight-controller setup — in progress.
- Altitude hold and vertical stability — in progress.
- GPS-independent horizontal localization and autonomous navigation — later stages.

Altitude hold controls the vertical position; it does not by itself prevent horizontal drift.

## What I'm studying

- Visual odometry and visual-inertial odometry (VIO)
- IMU measurements, bias and drift
- Kalman filtering and state estimation
- Visual SLAM and loop closure
- Evaluation using public visual-inertial datasets

## Repository

- [Research papers](papers/README.md) — reading list with original paper links.
- [References](papers/references.bib) — bibliography for the literature review.
- [Reading notes](notes/README.md) — space to record observations and questions as I read.

The repository currently contains literature and research notes while practical work on manual flight and altitude hold is underway. Implementation files, flight logs and experimental results will be added as they become available. Autonomous navigation has not yet been implemented here.

The papers belong to their respective authors and publishers. This repository links to original sources rather than mirroring PDFs without permission.
