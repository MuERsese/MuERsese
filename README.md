<div align="center">

# Hi, I'm Aobo (Bob) Guo 👋

### Robotics Perception · Autonomous Driving · 3D Gaussian Splatting

Incoming M.S. Robotics student at the University of Michigan  
First Class Honours EEE graduate from City University of Hong Kong

[![GitHub](https://img.shields.io/badge/GitHub-MuERsese-181717?style=flat-square&logo=github)](https://github.com/MuERsese)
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

## Selected work

| Project | What I built |
| --- | --- |
| **[3D Gaussian Splatting with LiDAR + Camera Input](https://github.com/MuERsese/3D-Gaussian-Splatting-with-LiDAR-Camera-Input)** | An end-to-end LiDAR-to-COLMAP pipeline that bypasses SfM and enables direct 3DGS training from point clouds, calibrated images, known poses, and camera intrinsics. Batched CUDA projection processes **500K points across 50 images in 2-5 seconds**, compared with 10-30 minutes using Python loops. |
| **[UF Evo Auto](https://github.com/MuERsese/uf_evo_auto)** | A reproducible trajectory-evaluation tool for Ultra-Fusion with TUM validation, timestamp alignment, evo APE/RPE, and tracking-loss detection. In M3DGR Dynamic03 testing, GNSS fusion reduced ATE RMSE from **1.03 m to 0.225 m**. |
| **[Underwater 360° Photosphere Stitching](https://github.com/MuERsese/image_stitching-_Xfeat)** | A Python/OpenCV perception pipeline combining stereo calibration, Laplacian keyframe selection, XFeat matching, USAC_MAGSAC homography estimation, chained warps, and weighted blending. Integrated into a 5 m waterproof ROS2 camera system with **95% alignment accuracy**. |
| **[Stereo 3D Measurement](https://github.com/MuERsese/SteroMeasurment_C)** | A C++/OpenCV system for calibrated stereo rectification, disparity-based triangulation, Q-matrix reprojection, and metric 3D measurement. The project received **Second Prize** at an international marine technology competition. |

## Technical toolbox

**Robotics & 3D vision**

![ROS](https://img.shields.io/badge/ROS%2FROS2-22314E?style=flat-square&logo=ros&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch%20%2F%20CUDA-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![COLMAP](https://img.shields.io/badge/COLMAP-3D_Reconstruction-2F6F9F?style=flat-square)
![PCL](https://img.shields.io/badge/PCL-Point_Clouds-3070A8?style=flat-square)
![SLAM](https://img.shields.io/badge/SLAM-Sensor_Fusion-0F766E?style=flat-square)

**Optimization & development**

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Ceres](https://img.shields.io/badge/Ceres%20%2F%20g2o-Nonlinear_Optimization-7C3AED?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)

## Education & recognition

- **University of Michigan, Ann Arbor** — M.S. in Robotics, incoming Fall 2026
- **City University of Hong Kong** — B.Eng. in Electrical and Electronic Engineering, First Class Honours · cum laude
- **Recognition** — Chan Sui Hung Best Student Award · Mentor Service Award · HSBC Prosperity Hall Tutor & IT Team Lead

---

<div align="center">

I am always interested in thoughtful conversations about robotics perception, SLAM, and 3D reconstruction.

**[Explore my repositories](https://github.com/MuERsese?tab=repositories) · [Get in touch](mailto:aoboguo@umich.edu)**

</div>
