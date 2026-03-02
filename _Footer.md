# Project 6: Development of SLAM and Re-localization Package in DORA 

SLAM (Simultaneous Localization and Mapping) and re-localization shall be developed as independent modules to provide accurate environmental maps and initial localization for the core navigation system. The detailed requirements are as follows:

## 1. Development of LiDAR SLAM Operator
- Realize real-time localization and point cloud map construction of the robot in unknown environments. Select and integrate a mature LiDAR SLAM algorithm (e.g., NDT_mapping or LIO-SAM) for secondary development and in-depth adaptation to ensure stable operation under the DORA data flow.

- Input: LiDAR data, robot odometry data

- Output: Real-time pose estimation

## 2. IMU/LiDAR Fusion Localization Operator

- Implement NDT/AMCL localization algorithms, and perform particle filter localization using LiDAR scan data and static maps.

- Input: LiDAR data, prior map (from the map server), configurable initial pose

- Output: High-precision real-time pose estimation of the robot in the map, which provides localization data for the navigation system.

## 3. Development of Map Server Operator

- Manage map loading, saving, and service provision.

- Map Loading: Load saved grid map files (PGM+YAML) and publish them as unified OccupancyGrid map messages for use by the localization and navigation modules.

- Map Saving: Receive real-time map data from the SLAM mapping operator, support saving the final map to the disk on command, and support output in point cloud map format and standard image format (e.g., PGM) + description file (YAML).

- Service Interface: Provide map request-response services, allowing other operators (e.g., localization, planning) to obtain static map data.