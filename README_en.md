# ORB-SLAM3

[日本語](README.md) | [English](README_en.md)

A fork of [UZ-SLAMLab/ORB_SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3). It includes `System::GetAllMapPoints()` and `System::SaveMap()`, which are used by the [ORB_SLAM3_ROS2 wrapper](https://github.com/TeamSOBITS/ORB_SLAM_ROS2).

## Contents

- [Repository layout](#repository-layout)
- [Requirements](#requirements)
- [Setup](#setup)

### Repository layout

```text
ORB_SLAM3/                       # ORB-SLAM3 core repository
├── include/                     # Core headers; System.h defines the public APIs
├── src/                         # Tracking, mapping, and other implementations
├── Thirdparty/                  # DBoW2, g2o, and Sophus
├── Vocabulary/                  # Compressed ORB vocabulary
├── Examples/                    # Camera- and dataset-specific examples and settings
├── Examples_old/                # Older examples
├── evaluation/                  # Trajectory evaluation data and scripts
├── CMakeLists.txt               # Core build configuration
└── build.sh                     # Builds the core and Thirdparty; extracts the vocabulary
```

The build creates `build/`, `lib/libORB_SLAM3.so`, and `Vocabulary/ORBvoc.txt`.

## Requirements

| Item | Environment |
| --- | --- |
| OS | Ubuntu 22.04 |
| Build libraries | OpenCV 4.2 or newer, Eigen3 3.1 or newer, Pangolin |

## Setup

Install the [upstream ORB-SLAM3 prerequisites](https://github.com/UZ-SLAMLab/ORB_SLAM3#1-prerequisites), then clone the `main` branch of this fork.

```bash
cd ~
git clone -b main https://github.com/TeamSOBITS/ORB_SLAM3.git
cd ORB_SLAM3
./build.sh
```

`build.sh` builds the Thirdparty libraries and ORB-SLAM3 and extracts `Vocabulary/ORBvoc.txt`. Confirm that `lib/libORB_SLAM3.so` exists when it finishes.

See the [ORB_SLAM3_ROS2 README](https://github.com/TeamSOBITS/ORB_SLAM_ROS2/blob/main/README_en.md) for wrapper installation and launch commands.
