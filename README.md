<div align="center">

# Hi, I'm Aobo (Bob) Guo 👋

### Robotics Perception · Autonomous Driving · 3D Gaussian Splatting

M.S. Robotics student at the University of Michigan  
First Class Honours EEE graduate (cum laude) from City University of Hong Kong

[![Resume](https://img.shields.io/badge/Resume-PDF-B31B1B?style=flat-square&logo=adobeacrobat&logoColor=white)](https://github.com/MuERsese/MuERsese/blob/main/Aobo_Guo_Resume.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Aobo_Guo-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/aobo-guo040510)
[![Email](https://img.shields.io/badge/Email-aoboguo%40umich.edu-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:aoboguo@umich.edu)

</div>

---

## About me

I build perception systems that connect **geometry, optimization, and learning** for robots operating in the real world. My recent work focuses on LiDAR-camera reconstruction, visual-inertial SLAM evaluation, GPU-accelerated 3D vision, and underwater perception.

- 🔭 Converting calibrated LiDAR + camera data directly into COLMAP models for 3DGS
- ⚡ Accelerating large-scale point projection with batched PyTorch/CUDA
- 🤖 Benchmarking LiDAR-visual-inertial fusion under dynamic and GNSS-denied conditions
- 🌊 Developing stereo measurement and panoramic reconstruction for underwater robots

## Latest project: MBot Autonomy Stack

[Botlab](https://github.com/MuERsese/botlab) is a ROS 2 Jazzy autonomy stack for the MBot Classic, connecting motion control and odometry with mapping, localization, planning, exploration and task execution. Developed for the ROB 550 Botlab competition.

**Competition footage**

| Competition course | Competition maze |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/MuERsese/botlab/main/competition-course.gif" alt="MBot on the competition course" width="320" height="180"> | <img src="https://raw.githubusercontent.com/MuERsese/botlab/main/competition-maze.gif" alt="MBot in the competition maze" width="320" height="180"> |

**Speed and accuracy runs**

| Speed run | Accuracy run |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/MuERsese/botlab/main/speed-run.gif" alt="MBot navigating an obstacle course during a speed run" width="320" height="180"> | <img src="https://raw.githubusercontent.com/MuERsese/botlab/main/accuracy-run.gif" alt="MBot navigating an obstacle course during an accuracy run" width="320" height="180"> |

**Control & odometry:** rotate-translate-rotate and pure pursuit controllers, wheel PID and gyro-assisted odometry.

**SLAM & navigation:** occupancy-grid mapping, Monte Carlo localization, path planning and frontier exploration.

**Autonomous missions:** accuracy and speed runs, factory patrol and warehouse challenge.

**Demos:** [Accuracy run](https://drive.google.com/file/d/1Iq7l8cBk_i9N3-dJ6_P_RnlgxlCgSvOy/view?usp=sharing) · [Speed run](https://drive.google.com/file/d/1HHdjXwNJa_zAxn2_8IoXpUwcZ22IleJ6/view?usp=sharing)

[Code](https://github.com/MuERsese/botlab) · [Competition details](https://rob550-docs.github.io/docs/botlab/checkpoints/competition.html)

## Selected work

| Project | What I built |
| --- | --- |
| **[3D Gaussian Splatting with LiDAR + Camera Input](https://github.com/MuERsese/3D-Gaussian-Splatting-with-LiDAR-Camera-Input)** | An end-to-end LiDAR-to-COLMAP pipeline that bypasses SfM and enables direct 3DGS training from point clouds, calibrated images, known poses, and camera intrinsics. Configurable voxel-grid, random, and uniform downsampling produce a **500K-point working cloud**. For point-to-camera association across 50 images, vectorized PyTorch/CUDA batch projection reduces runtime from **10-30 minutes to 2-5 seconds** versus nested Python loops. LiDAR- and COLMAP-initialized 3DGS are benchmarked using PSNR, SSIM, and LPIPS. |
| **[UF Evo Auto](https://github.com/MuERsese/uf_evo_auto)** | A reproducible trajectory-evaluation tool for Ultra-Fusion with TUM validation, timestamp alignment, evo APE/RPE, and tracking-loss detection. In M3DGR Dynamic03 testing, GNSS fusion reduced ATE RMSE from **1.03 m to 0.225 m**. |
| **[Underwater 360° Photosphere Stitching](https://github.com/MuERsese/image_stitching-_Xfeat)** | A Python/OpenCV perception pipeline combining stereo calibration, Laplacian keyframe selection, XFeat matching, USAC_MAGSAC homography estimation, chained warps, and weighted blending. Integrated into a 5 m waterproof ROS2 camera system with **95% alignment accuracy**. |
| **[Stereo 3D Measurement](https://github.com/MuERsese/SteroMeasurment_C)** | A C++/OpenCV system for calibrated stereo rectification, disparity-based triangulation, Q-matrix reprojection, and metric 3D measurement. The project received **Second Prize** at an international marine technology competition. |

## Technical toolbox

**Optimization & geometry**

![Ceres Solver](https://img.shields.io/badge/Ceres_Solver-7C3AED?style=flat-square)
![g2o](https://img.shields.io/badge/g2o-6D28D9?style=flat-square)
![Sophus](https://img.shields.io/badge/Sophus-5B21B6?style=flat-square)
![Eigen](https://img.shields.io/badge/Eigen-4338CA?style=flat-square)
![Nonlinear Least Squares](https://img.shields.io/badge/Nonlinear_Least_Squares-3730A3?style=flat-square)
![Pose-Graph Optimization](https://img.shields.io/badge/Pose--Graph_Optimization-312E81?style=flat-square)

**Robotics & 3D vision**

![ROS](https://img.shields.io/badge/ROS%2FROS2-22314E?style=flat-square&logo=ros&logoColor=white)
![SLAM](https://img.shields.io/badge/SLAM-0F766E?style=flat-square)
![LiDAR-Visual-Inertial Fusion](https://img.shields.io/badge/LiDAR--Visual--Inertial_Fusion-0E7490?style=flat-square)
![Stereo Reconstruction](https://img.shields.io/badge/Stereo_Reconstruction-0369A1?style=flat-square)
![3DGS](https://img.shields.io/badge/3D_Gaussian_Splatting-2563EB?style=flat-square)
![COLMAP](https://img.shields.io/badge/COLMAP-3D_Reconstruction-2F6F9F?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![PCL](https://img.shields.io/badge/PCL-Point_Clouds-3070A8?style=flat-square)

**Programming & machine learning**

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-E86E05?style=flat-square)
![VHDL](https://img.shields.io/badge/VHDL-8B5CF6?style=flat-square)

**Systems & tools**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![NVIDIA Jetson Xavier](https://img.shields.io/badge/NVIDIA_Jetson_Xavier-76B900?style=flat-square&logo=nvidia&logoColor=white)
![FPGA](https://img.shields.io/badge/FPGA-DC2626?style=flat-square)

## Education

- **University of Michigan, Ann Arbor** — M.S. in Robotics, incoming Fall 2026
- **City University of Hong Kong** — B.Eng. in Electrical and Electronic Engineering, First Class Honours · cum laude

---

<div align="center">

I am always interested in thoughtful conversations about robotics perception, SLAM, and 3D reconstruction.

**[Explore my repositories](https://github.com/MuERsese?tab=repositories) · [Get in touch](mailto:aoboguo@umich.edu)**

</div>
