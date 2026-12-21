---
title: "ORB-SLAM3 vs Cartographer vs LIO-SAM vs RTAB-Map in 2026: Two of the Four Are Frozen"
date: "2026-12-22"
tags: ["slam", "robotics", "ros2", "lidar", "open-source-alternatives", "self-hosted-tools"]
draft: false
cover: "/img/screenshots/lio-sam-system-architecture.jpg"
---

Pick a SLAM framework in 2026 by star count and you will ship a dead dependency. The two most-starred repos in this comparison — ORB-SLAM3 (9,326 stars) and Cartographer (8,039 stars) — have not seen a commit since **July 2024** and **January 2024** respectively, and Cartographer's own README opens with the sentence: "**Cartographer is no longer actively maintained.**" Meanwhile RTAB-Map pushed code **two days ago** and LIO-SAM shipped a fix in **November 2026**.

That inversion matters because SLAM is the one part of a robot stack you cannot rip out later. Sensor calibration, vocabulary files, loop-closure databases and map formats all get baked into your pipeline. Choose a frozen upstream and you inherit a frozen toolchain: ORB-SLAM3's build instructions still reference Ubuntu 16.04 and `libpython2.7-dev`.

## TL;DR: What to Pick in 2026

- **Lidar + IMU, ROS 2, production fleet** → **RTAB-Map**. It is the only project here with released ROS 2 binaries for Jazzy, Kilted and Rolling, an official Docker image, and a maintainer who commits weekly.
- **Pure lidar-inertial odometry on ROS 1, you control the build** → **LIO-SAM**. Clean two-graph architecture, BSD-3, and a repo small enough to audit in an afternoon.
- **Visual/stereo SLAM on a drone, current toolchain** → **ORB-SLAM3**, but budget for a container: pin OpenCV 4.4 and expect to build Pangolin yourself.
- **2D warehouse/factory floor plans** → **Cartographer** is still excellent *if you consume it through the ROS 2 fork* (`ros2/cartographer`), where the binary packages are maintained. Never depend on the upstream repo.
- **New project starting today** → do not pick Cartographer. Pick RTAB-Map and add LIO-SAM only if you need a second opinion on odometry.

## The Four Contenders Side by Side

| | **ORB-SLAM3** | **Cartographer** | **LIO-SAM** | **RTAB-Map** |
|---|---|---|---|---|
| Repo | UZ-SLAMLab/ORB_SLAM3 | cartographer-project/cartographer | TixiaoShan/LIO-SAM | introlab/rtabmap |
| Stars | 9,326 | 8,039 | 5,000 | 4,175 |
| License | GPL-3.0 (copyleft) | Apache-2.0 | BSD-3-Clause | Custom BSD-style |
| Last push | 2024-07-24 | 2024-01-05 | 2026-11-27 | 2026-12-20 |
| Sensors | Monocular, stereo, RGB-D, +IMU | 2D/3D lidar, +IMU | 3D lidar + 9-axis IMU | Stereo, RGB-D, lidar, +IMU |
| ROS 2 support | Community only | Fork `ros2/cartographer` | `ros2` branch (source) | Released binaries, 5 distros |
| Official container | No | No | Root `Dockerfile` | Docker Hub `introlab3it/rtabmap` |
| Loop closure | Yes (DBoW2 + g2o) | Yes | Yes (GTSAM factor graph) | Yes, with long-term memory |
| Build cost | High (Pangolin, old OpenCV) | Medium | Low (catkin) | Low (apt/docker) |

Note the licence column before you read anything else. ORB-SLAM3 is **GPL-3.0**, which for a shipped robot platform is a real commercial decision, not a footnote — the other three are permissive.

## Pick by Use Case

| Your situation | Use this | Why |
|---|---|---|
| Delivery robot, lidar + IMU, ROS 2 Jazzy | RTAB-Map | Only option with apt binaries you won't have to patch |
| Drone with a stereo camera, offline post-processing | ORB-SLAM3 | Best documented visual-inertial pipeline, offline `./build.sh` |
| Warehouse AMR, 2D occupancy grid | Cartographer via ROS fork | Sliding-window 2D submaps still unbeaten for flat floors |
| Research vehicle, custom factor graph | LIO-SAM | Two-graph design is readable; you can fork the second graph |
| Long-running robot that revisits places for weeks | RTAB-Map | Memory management with bounded RAM is its core design goal |
| You need GPS drift correction | LIO-SAM or LIO-SAM `ros2` branch | GPS factor ships in `mapOptimization.cpp` |

## ORB-SLAM3 — The Visual Reference Implementation, on a 2018 Toolchain

ORB-SLAM3 remains the most complete open visual-inertial SLAM system: monocular, stereo, RGB-D, each with an inertial variant, plus a multi-map "Atlas" that survives tracking loss and a `Thirdparty/` folder that vendors the exact DBoW2 and g2o versions it expects. That vendoring is why it builds at all — there is no dependency resolution step to break.

The README's prerequisites section is where 2026 runs into trouble. It states the library was tested on **Ubuntu 16.04 and 18.04**, requires a **C++11** compiler, **OpenCV at least 3.0** ("tested with 3.2.0 and 4.4.0"), **Eigen3 at least 3.1.0**, and lists `sudo apt install libpython2.7-dev` for the trajectory alignment script. OpenCV 3.x and Python 2.7 are gone from every current LTS distro, so expect to build a container rather than native install.

Build and run look like this — the `build.sh` script compiles the vendored third-party libs first, then ORB_SLAM3 itself, and drops `libORB_SLAM3.so` in `lib/`:

```bash
git clone https://github.com/UZ-SLAMLab/ORB_SLAM3.git
cd ORB_SLAM3
chmod +x build.sh
./build.sh

# Stereo-inertial run on an Intel RealSense D435i, from the README:
./Examples/Stereo-Inertial/stereo_inertial_realsense_D435i \
  Vocabulary/ORBvoc.txt Examples/Stereo-Inertial/RealSense_D435i.yaml
```

The `Examples/` directory ships five sensor configurations (Monocular, Monocular-Inertial, Stereo, Stereo-Inertial, RGB-D, RGB-D-Inertial) plus EuRoC dataset launch scripts, which is genuinely convenient — you get a working pipeline before you touch hardware. ROS support is optional and, per the README, was tested against **ROS Melodic on Ubuntu 18.04**. If your stack is ROS 2, treat ORB-SLAM3 as a standalone binary that publishes a pose over your own bridge.

## Cartographer — Excellent 2D Mapping, Officially Retired

Cartographer's sliding-window submapping with scan matching is still the nicest way to turn a single 2D lidar into a clean floor plan, and the Apache-2.0 licence makes it the friendliest legal option in this list. But the upstream README no longer pretends: it declares the project **not actively maintained**, explains that ROS binary packages come from a **fork** (`ros2/cartographer`), and adds that "the ROS fork of Cartographer is only maintained in a limited capacity. No new development takes place on this fork, but pull requests may be merged at the maintainers' discretion."

Read that carefully, because the practical consequence is a split-brain dependency tree:

- The upstream `cartographer` repo (8,039 stars, last push 2024-01-05) is effectively archived.
- The ROS wrapper `cartographer_ros` (1,863 stars, last push 2024-03-10) is frozen too.
- Distribution packages you install with `apt` are built from the ROS fork, not from either repo above.

So the only sane 2026 configuration is to consume it through the ROS 2 binary packages and never patch upstream:

```bash
sudo apt install ros-${ROS_DISTRO}-cartographer ros-${ROS_DISTRO}-cartographer-ros
```

Its documentation lives at `google-cartographer-ros.readthedocs.io`. Treat the dependency as a vendored component with a two-year-old codebase: it will map your warehouse fine, and it will never receive a security fix.

## LIO-SAM — The Lidar-Inertial Workhorse

LIO-SAM is the odd one out: small, permissively licensed, and still alive. Its design is a pair of factor graphs. A `mapOptimization.cpp` graph fuses lidar odometry factors with GPS factors and lives for the whole run; an `imuPreintegration.cpp` graph fuses IMU and lidar odometry to estimate IMU bias and is reset periodically so it can produce odometry **at IMU rate**. The README's claim is that this runs "up to 10x faster than real-time", and the split is why: the cheap high-rate graph never pays for loop closure.

![LIO-SAM running on a Clearpath Jackal ground platform](/img/screenshots/lio-sam-jackal-platform.jpg "LIO-SAM on the Jackal UGV, an officially supported lidar-inertial platform")

Installation is the least painful of the four if you are on ROS 1, and notably the dependency list is short — navigation, robot_localization, robot_state_publisher, and GTSAM from the Borglab PPA:

```bash
sudo apt-get install -y ros-kinetic-navigation \
  ros-kinetic-robot-localization \
  ros-kinetic-robot-state-publisher
sudo add-apt-repository ppa:borglab/gtsam-release-4.0
sudo apt install libgtsam-dev libgtsam-unstable-dev

cd ~/catkin_ws/src
git clone https://github.com/TixiaoShan/LIO-SAM.git
cd .. && catkin_make
```

Two caveats cost people whole days. First, the default branch is the **ROS 1** implementation tested on Kinetic and Melodic; the ROS 2 port lives on the `ros2` branch — a `git clone` without `-b ros2` gets you the old one. Second, the repo does ship a root `Dockerfile` (there is no compose file), so a containerised build works:

```bash
git clone https://github.com/TixiaoShan/LIO-SAM.git && cd LIO-SAM
docker build -t liosam-kinetic-xenial .
```

## RTAB-Map — The Only One Still Shipping

RTAB-Map is a graph SLAM library built around one idea the others treat as an afterthought: **bounded memory**. It maintains a "long-term memory" of older nodes and transfers them out of working memory when the map grows, which is what makes week-long runs on a robot with 4 GB of RAM possible. It handles stereo, RGB-D, 2D and 3D lidar, with IMU fusion for each, and its loop-closure detection is the part people cite in papers.

The 2026 release surface is the differentiator. Its README's compatibility table lists released packages for **ROS 2 Humble, Iron, Jazzy, Kilted, Lyrical and Rolling** — Lyrical and Rolling targeting Ubuntu 26.04 — and marks ROS 1 Noetic as EOL. Jazzy and Kilted both show green build badges, meaning apt binaries built from source that you did not compile:

```bash
sudo apt install ros-${ROS_DISTRO}-rtabmap-ros

# or the official image
docker pull introlab3it/rtabmap
```

The repo also carries devcontainers per distro (`noble`, `noble-kilted`, `rolling`) and per-platform Dockerfiles under `docker/`. For a fleet you intend to keep patching through 2027, this is the only project in the comparison where "upgrade path" is a solved problem.

Once a map exists, the next question is what to do with the point cloud: filtering, downsampling, meshing and format conversion. Our [self-hosted point cloud processing guide](../2026-06-08-self-hosted-point-cloud-processing-pcl-open3d-pdal/) covers PCL, Open3D and PDAL for exactly that step.

## Deployment Traps That Cost Real Days

**1. Star count is not maintenance.** ORB-SLAM3 has 2.2× LIO-SAM's stars and 2.3 years less recent activity. Check `pushedAt` before the badge.

**2. GPL-3.0 propagates.** ORB-SLAM3 is GPL-3.0. If you ship a robot with a modified ORB-SLAM3 linked into a proprietary navigation stack, you have a licensing conversation to have. The other three are BSD/Apache.

**3. Implicit ROS 1 default branches.** LIO-SAM (`ros2` branch) and ORB-SLAM3 (optional ROS examples tested on Melodic) both default to ROS 1. On a ROS 2 Jazzy host, neither installs cleanly without a container.

**4. Lidar input requirements are stricter than the docs suggest.** LIO-SAM expects per-point `time` and `ring` fields plus a 9-axis IMU. A driver that publishes valid XYZ point clouds without those fields produces an empty map and no error message — check the point type before debugging the algorithm.

**5. Dockerfiles, not compose files.** Of the four, only LIO-SAM (`Dockerfile`) and RTAB-Map (`docker/bionic/Dockerfile` and a published image) containerise. There is no official `docker-compose.yml` in any of these repos — plan to write your own with `network_mode: host`, because ROS 2 DDS discovery does not cross a bridge network by default.

**6. Old OpenCV is a transitive disaster.** ORB-SLAM3 wants OpenCV 3.2–4.4 and Eigen ≥3.1.0. On Ubuntu 24.04 you get OpenCV 4.6 and a conflicting GCC major version. Build inside a pinned `ubuntu:18.04` image; do not try to satisfy it on the host.

If you want to validate a pipeline before touching hardware, our [robotics simulation comparison](../2026-06-09-self-hosted-robotics-simulation-gazebo-webots-coppeliasim-guide/) covers Gazebo, Webots and CoppeliaSim — all three can publish the sensor topics these frameworks expect.

## FAQ

**Is ORB-SLAM3 abandoned?**
Not formally — no archive notice — but the last commit is 2024-07-24 and its build docs target Ubuntu 16.04/18.04. Treat it as frozen. It still works well inside a container and remains the reference implementation for visual-inertial SLAM.

**Can I use Cartographer in 2026?**
Yes, through the ROS 2 fork. The upstream README states the project is "no longer actively maintained" and that ROS binaries come from a fork maintained "in a limited capacity" with "no new development". For 2D mapping it is fine; for anything long-lived, prefer RTAB-Map.

**Which of these supports ROS 2 out of the box?**
RTAB-Map is the only one with released apt packages for multiple ROS 2 distros (Humble through Rolling) and an official Docker image. LIO-SAM has a `ros2` branch you build from source; ORB-SLAM3 and Cartographer need the ROS fork or your own bridge.

**Do any of them need a GPU?**
No. All four are CPU pipelines — ORB-SLAM3 uses ORB features and g2o optimization, Cartographer uses scan matching, LIO-SAM and RTAB-Map use factor graphs. ORB-SLAM3 notes an i7-class CPU for real-time performance. RTAB-Map is the lightest on memory because of its long-term memory design.

**What is the minimum sensor set to get started?**
For LIO-SAM: a 3D lidar publishing `time`/`ring` per point plus a 9-axis IMU. For ORB-SLAM3: a calibrated stereo camera (or one RGB-D camera). For Cartographer: a 2D lidar. RTAB-Map accepts all of the above plus wheel odometry.

**Can these run as a self-hosted service on a robot or a small server?**
Yes — this is the practical argument for them over cloud SLAM. They are C++ binaries with no phone-home requirement, and RTAB-Map's Docker image and per-distro devcontainers make it the easiest to pin on a 4 GB industrial PC. For the surrounding stack, see our [ROS 2 navigation and MoveIt 2 guide](../2026-06-05-self-hosted-ros2-robotics-navigation2-moveit2-guide/).

**Which one should a beginner learn first?**
RTAB-Map if you have a ROS 2 setup, because you can install it from apt and see a map in one evening. ORB-SLAM3 if your interest is visual SLAM theory, because the `Examples/` folder gives you runnable stereo-inertial pipelines on public datasets.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "ORB-SLAM3 vs Cartographer vs LIO-SAM vs RTAB-Map in 2026: Two of the Four Are Frozen",
  "description": "Comparison of four open-source SLAM frameworks in 2026: ORB-SLAM3, Cartographer, LIO-SAM and RTAB-Map, with live GitHub activity data, install commands and deployment traps.",
  "datePublished": "2026-12-22",
  "dateModified": "2026-12-22",
  "author": {
    "@type": "Organization",
    "name": "OpenSwap Guide"
  },
  "publisher": {
    "@type": "Organization",
    "name": "OpenSwap Guide",
    "logo": {
      "@type": "ImageObject",
      "url": "https://hopkdj.github.io/openswap-guide/logo.png"
    }
  }
}
</script>

---

**💰 想测试你的市场判断力？我用 [Polymarket](https://polymarket.com/?r=fc8a0) 做预测市场交易——这是全球最大的预测市场平台，从大选结果到技术监管时间线，什么都可以押注。和赌博不同，这是真正的信息市场：你懂的信息越多，胜率越高。我靠预测技术相关事件的走向已经赚了不少。用我的邀请链接注册：**[Polymarket.com](https://polymarket.com/?r=fc8a0)
