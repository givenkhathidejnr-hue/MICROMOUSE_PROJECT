# KBHSIM004 — Autonomous Micromouse Firmware

A Simulink/Stateflow control system for an autonomous micromouse robot, deployed to an STM32L4 microcontroller via MATLAB Embedded Coder.

The mouse explores an unknown maze using depth-first search with backtracking, mapping every reachable cell with front, left, and right time-of-flight sensors. Once the maze is fully explored, it computes the shortest path back to its starting cell via breadth-first search and drives it.

Motion control fuses wheel encoder odometry with a gyroscope through a complementary filter for heading estimation, uses PID control for distance and heading tracking, and applies time-of-flight wall-following for lateral position correction.
