# Research papers

Reading list for GPS-independent localization. The order is meant to make the concepts easier to follow, starting with surveys and moving into estimation, SLAM and evaluation. These are papers to read, not a claim that I have implemented or reviewed every method.

## 1. Background and literature review

| Paper | Why read it |
| --- | --- |
| Chang et al., *A review of UAV autonomous navigation in GPS-denied environments* (2023). [Paper](https://doi.org/10.1016/j.robot.2023.104533) | Overview of navigation approaches and sensing options. |
| Jarraya et al., *Gnss-denied unmanned aerial vehicle navigation: analyzing computational complexity, sensor fusion, and localization methodologies* (2025). [Open-access paper](https://doi.org/10.1186/s43020-025-00162-z) | Compare relative and absolute localization approaches and their limitations. |

## 2. Visual-inertial odometry and state estimation

| Paper | Why read it |
| --- | --- |
| Mourikis and Roumeliotis, *A Multi-State Constraint Kalman Filter for Vision-aided Inertial Navigation* (2007). [Author technical report](https://intra.ece.ucr.edu/~mourikis/tech_reports/TR_MSCKF.pdf) | Understand a classical EKF-based visual-inertial estimator. |
| Qin et al., *VINS-Mono: A Robust and Versatile Monocular Visual-Inertial State Estimator* (2018). [Preprint](https://arxiv.org/abs/1708.03852) · [PDF](https://arxiv.org/pdf/1708.03852) | Understand camera and IMU fusion, initialization and drift. |
| Forster et al., *On-Manifold Preintegration for Real-Time Visual-Inertial Odometry* (2017). [Preprint](https://arxiv.org/abs/1512.02363) · [PDF](https://arxiv.org/pdf/1512.02363) | Learn the background for IMU preintegration; read after basic rotation and probability concepts. |

## 3. Visual SLAM

| Paper | Why read it |
| --- | --- |
| Campos et al., *ORB-SLAM3: An Accurate Open-Source Library for Visual, Visual-Inertial, and Multimap SLAM* (2021). [Preprint](https://arxiv.org/abs/2007.11898) · [PDF](https://arxiv.org/pdf/2007.11898) | Study the distinction between odometry and mapping, and the role of loop closure. |
| Labbé and Michaud, *RTAB-Map as an open-source lidar and visual simultaneous localization and mapping library for large-scale and long-term online operation* (2019). [Journal](https://doi.org/10.1002/rob.21831) · [Preprint](https://arxiv.org/abs/2403.06341) | Understand RGB-D mapping and loop closure at a conceptual level. |

## 4. Public datasets and evaluation

| Paper | Why read it |
| --- | --- |
| Burri et al., *The EuRoC micro aerial vehicle datasets* (2016). [Paper](https://doi.org/10.1177/0278364915620033) · [Dataset](https://projects.asl.ethz.ch/datasets/euroc-mav/) | Understand synchronized camera/IMU measurements and ground truth. |
| Schubert et al., *The TUM VI Benchmark for Evaluating Visual-Inertial Odometry* (2018). [Preprint](https://arxiv.org/abs/1804.06120) · [PDF](https://arxiv.org/pdf/1804.06120) | Learn how VIO datasets and evaluation are designed. |

## Reading notes

Use [this template](../notes/README.md) for personal notes. The descriptions above are short reading objectives based on the published paper descriptions; they are not experiment results or full-paper reviews.

PDFs are linked to the publisher or author's copy. Local PDFs can be kept in `papers/local/`, which Git ignores. Check the original license before redistributing any full paper.
