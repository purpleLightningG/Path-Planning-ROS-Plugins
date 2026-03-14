# Path-Planning-ROS-Plugins

To make this as easy as possible for you to share your hard work, I have consolidated the entire project description into one single, comprehensive block. This includes the setup, the logic, and the technical hurdles we solved together.

Copy the entire block below and paste it into your `README.md` file:

```markdown
# ROS Navigation Plugins: A* and D* Lite Path Planning

A professional implementation of custom Global Planner plugins for the **ROS Noetic** Navigation Stack. This project demonstrates how to interface custom pathfinding algorithms with the `move_base` node using the `nav_core` API.

---

## 🚀 Overview
This repository contains a ROS package that implements an **A* Search Algorithm** from scratch as a C++ plugin. The planner is fully integrated with the ROS Navigation Stack, allowing a robot to navigate in simulated environments like Gazebo using custom logic instead of the default `navfn`.

### Key Features:
* **A* Implementation:** 8-connected grid search with Euclidean heuristic.
* **Plugin Architecture:** Uses `pluginlib` to dynamically load the planner into `move_base`.
* **Simulation Ready:** Pre-configured for TurtleBot3 Gazebo environments.
* **Costmap Integration:** Direct interaction with `costmap_2d` for obstacle avoidance.

---

## 📂 Repository Structure
```text
custom_planner/
├── include/custom_planner/
│   └── astar_planner.h      # C++ Header (Class definition & nav_core interface)
├── src/
│   └── astar_planner.cpp    # C++ Implementation (A* search loop & logic)
├── launch/
│   └── test_astar.launch    # Integrated simulation launch file
├── bgp_plugin.xml           # Pluginlib registration manifest
├── CMakeLists.txt           # Build instructions for C++ shared library
└── package.xml              # Package dependencies and plugin exports

```

---

## 🛠️ Prerequisites & Installation

### 1. System Requirements

* **OS:** Ubuntu 20.04 (Focal Fossa)
* **ROS:** Noetic Ninjemys

### 2. Dependency Resolution

This project requires the ROS Navigation Stack and TurtleBot3 simulation packages. If you encounter "EXPKEYSIG" errors during installation, update the ROS GPG keys first:

```bash
# Fix GPG Key errors
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654

# Install necessary packages
sudo apt update
sudo apt install ros-noetic-navigation ros-noetic-turtlebot3-simulations ros-noetic-turtlebot3-navigation python3-catkin-tools

```

### 3. Build Instructions

Clone this repository into your catkin workspace and build. Note: If `catkin_make` is not found, use the absolute path to the ROS binary.

```bash
cd ~/catkin_ws/src
git clone <your-repo-link>
cd ~/catkin_ws

# Build using catkin_make or catkin build
/opt/ros/noetic/bin/catkin_make

# Source the workspace environment
source devel/setup.bash

```

---

## 🕹️ Running the Simulation

1. **Set the Robot Model:**
```bash
export TURTLEBOT3_MODEL=burger

```


2. **Launch the Integrated Simulation:**
This command starts Gazebo (World), RViz (Visuals), and move_base (Planner) with the custom A* plugin enabled:
```bash
roslaunch custom_planner test_astar.launch

```


3. **Command the Robot:**
* In **RViz**, use the **2D Pose Estimate** tool to localize the robot on the map.
* Use the **2D Nav Goal** tool to set a destination.
* Monitor the terminal output to see `[INFO] A* is calculating a path...`



---

## 🧠 Technical Highlights

### Coordinate Transformation

The planner converts real-world coordinates (meters) into grid indices using the `costmap_2d` API.

* **World to Map:** `costmap_->worldToMap(wx, wy, mx, my)`
* **Map to World:** `costmap_->mapToWorld(mx, my, wx, wy)`

### A* Search Logic

The algorithm maintains a **Priority Queue** (Open List) to explore nodes based on the total cost $f(n) = g(n) + h(n)$:

* **g(n):** Cumulative distance from the start node.
* **h(n):** Euclidean distance to the goal.
* **Obstacles:** The planner skips any cell with a cost $\ge 253$ (Lethal/Inscribed obstacles).

### Plugin Registration

The class is exported using `PLUGINLIB_EXPORT_CLASS` and registered in `package.xml` under the `<export>` tag, making it discoverable by the `nav_core::BaseGlobalPlanner` interface.

---

## 📈 Roadmap

* [x] A* Implementation: Static path planning with 8-connected grid search.
* [ ] **D* Lite:** Implement incremental re-planning for dynamic obstacles.
* [ ] **RRT*:** Add sampling-based planning for high-dimensional or complex spaces.
* [ ] **Path Smoothing:** Implement B-Spline or Bezier curves to smooth the 8-connected grid paths.

---

**Author:** Shahriar

**License:** MIT

```

---


```
