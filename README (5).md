# Vision-Based Maze Solving with the MyCobot Pro 600

An end-to-end pipeline that lets a **MyCobot Pro 600** robotic arm autonomously see, solve, and physically trace a path through a 5×5 maze — using computer vision for perception, graph search for path planning, and inverse kinematics for execution, validated first in a digital twin before running on the real robot.

> Report submitted as coursework for **RAS545: Robotic Systems I**, Arizona State University (Instructor: Dr. Mostafa Yourdkhani, Lab Incharge: Rajdeep Adak).
> Team: Aldrin Inbaraj Augustin Ponraj, Jason Tuttle, Saketh Bettakonda

## Overview

This project extends a prior vision-based path planning system by adding **maze-solving intelligence**: the robot captures an image of a physical 5×5 maze, identifies start/goal points and wall structure using OpenCV, computes the shortest collision-free path with a graph search algorithm (BFS), converts that path into real-world coordinates, and executes it through inverse kinematics — first tested in a digital twin, then deployed on the physical arm.

## Pipeline

1. **Image Capture & Preprocessing** (OpenCV)
   - Crop the camera frame to the maze workspace
   - Detect the maze's **start** (red) and **goal** (green) points via HSV color masking
   - Extract wall structure to build a clean binary wall mask

2. **Grid & Adjacency Graph Construction**
   - Divide the maze into a 5×5 grid of cells
   - For each cell, check straight-line connectivity to its neighbors using the wall mask (`is_straight_path_clear`), building an adjacency graph — diagonal moves are disallowed to stay physically valid for the arm's motion

3. **Path Planning (BFS)**
   - Run breadth-first search over the adjacency graph to find the **shortest collision-free path** from start to goal
   - All possible routes are considered before converging on the shortest valid solution

4. **Pixel → Real-World Coordinate Conversion**
   - Convert the pixel-space path into real-world coordinates (meters) based on known physical board dimensions, normalizing and inverting axes to match the robot's frame of reference
   - Export the resulting waypoints to JSON

5. **Execution via Inverse Kinematics**
   - Feed the real-world waypoints to an IK solver to compute joint trajectories
   - Validate the motion in a **digital twin** of the MyCobot Pro 600 before running it on the physical robot
   - Execute on the real arm, tracing the maze path without crossing any walls

## Results

- The system successfully performed **fully autonomous** maze detection, path planning, and physical execution — no manual waypoint entry required
- The shortest valid path was correctly identified and traced by the robot without wall collisions in both the digital twin and real-world deployment

## Repo Contents

```
.
├── RAS545_Final_project.ipynb   # Full pipeline: image processing, graph BFS, coordinate conversion
├── RAS545_Lab5_team3.docx       # Full lab report (method, results, figures, conclusion)
├── robot_DT.mp4                 # Digital twin simulation solving the maze
└── robot_realtime.MOV           # Real MyCobot Pro 600 solving the maze
```

## Tech Stack

`OpenCV` · `NumPy` · `Python` (BFS graph search) · `MyCobot Pro 600` · Digital Twin simulation · Inverse Kinematics

## Related Work

This lab builds on a prior assignment's vision-based path planning system:
[github.com/inbarajaldrin/my_cobot_pro](https://github.com/inbarajaldrin/my_cobot_pro/blob/main/README.md)

## Demo

See `robot_DT.mp4` for the digital twin simulation and `robot_realtime.MOV` for the physical robot solving the maze end-to-end.
