# ORB-SLAM3

[日本語](README.md) | [English](README_en.md)

A fork of [UZ-SLAMLab/ORB_SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3).
The [ROS 2 wrapper](https://github.com/TeamSOBITS/ORB_SLAM3_ROS2) uses its added `System::GetAllMapPoints()` and `System::SaveMap()` APIs.

<img src="Screencast%20from%202026-09-13%2016-55-33.gif" alt="ORB-SLAM3 demonstration" width="600">

## Contents

- [Repository layout](#repository-layout)
- [Requirements](#requirements)
- [Installation](#installation)
- [References](#references)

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

## Installation

First, install the [ORB-SLAM3 prerequisites](https://github.com/UZ-SLAMLab/ORB_SLAM3#1-prerequisites).

Go to your home directory.

```bash
cd ~
```

Clone the core's `main` branch.

```bash
git clone -b main https://github.com/TeamSOBITS/ORB_SLAM3.git
```

Enter the core directory.

```bash
cd ORB_SLAM3
```

Build the core.

```bash
./build.sh
```

`build.sh` builds the core and extracts the vocabulary. Check that `lib/libORB_SLAM3.so` exists.

See the [ORB_SLAM3_ROS2 README](https://github.com/TeamSOBITS/ORB_SLAM3_ROS2/blob/humble-devel/README_en.md) for wrapper installation and launch commands.

## References

- Original repository: [UZ-SLAMLab/ORB_SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3.git)
