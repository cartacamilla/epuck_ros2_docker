cmake_minimum_required(VERSION 3.5)
project(epuck_ros2)

# Default to C99
if(NOT CMAKE_C_STANDARD)
  set(CMAKE_C_STANDARD 99)
endif()

# Default to C++14
if(NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 14)
endif()

set(CMAKE_CXX_STANDARD_REQUIRED TRUE)

# find dependencies
find_package(ament_cmake REQUIRED)
find_package(ament_cmake_python REQUIRED)
find_package(rclcpp REQUIRED)
find_package(rclpy REQUIRED)
find_package(fmt REQUIRED)
find_package(std_msgs REQUIRED)
find_package(sensor_msgs REQUIRED)
find_package(cv_bridge REQUIRED)
find_package(vision_opencv REQUIRED)

set(BUILD_SHARED_LIBS OFF)

# get the epuck-client package
include(FetchContent)
FetchContent_Declare(
  epuck-client
  GIT_REPOSITORY https://gitlab.com/umrob/epuck-client.git
  GIT_TAG        ac04a62e101eadba43913d3363465fe151a14fa3
)

FetchContent_MakeAvailable(epuck-client)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# C++ example
add_executable(cpp_example src/cpp_example.cpp)

ament_target_dependencies(
  cpp_example
    rclcpp
    std_msgs
    sensor_msgs
    cv_bridge
    OpenCV
)

target_link_libraries(cpp_example fmt::fmt)

# Real robot driver
add_executable(robot_driver src/robot_driver.cpp)

ament_target_dependencies(
  robot_driver
    rclcpp
    std_msgs
    sensor_msgs
    cv_bridge
    OpenCV
)

target_link_libraries(
  robot_driver
    fmt::fmt
    epuck-robot
    epuck-drivers
    epuck-control
)

# Install everything
ament_python_install_package(${PROJECT_NAME})

install(TARGETS
  cpp_example robot_driver
  DESTINATION lib/${PROJECT_NAME}
)

install(PROGRAMS
  scripts/py_example.py
  DESTINATION lib/${PROJECT_NAME}
)

install(DIRECTORY
  launch urdf meshes config
  DESTINATION share/${PROJECT_NAME}
)

ament_package()
