cmake_minimum_required(VERSION 3.8)

project(industrial_arm_description)

# Find the ROS 2 build system
find_package(ament_cmake REQUIRED)

# Install robot description and configuration files
install(
  DIRECTORY urdf launch rviz
  DESTINATION share/${PROJECT_NAME}
)

# Register the ROS 2 package
ament_package()
