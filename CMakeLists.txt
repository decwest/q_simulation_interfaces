# Copyright 2025, Robotec.ai sp. z o.o.
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
#

cmake_minimum_required(VERSION 3.14)
project(q_simulation_interfaces)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)
find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)

find_package(simulation_interfaces 2 REQUIRED)
find_package(rclcpp_action REQUIRED)
find_package(pluginlib REQUIRED)
find_package(rviz_common REQUIRED)
# Match the Qt ABI exported by RViz, including systems with both Qt versions.
if(TARGET Qt6::Widgets)
  set(QT_WIDGETS Qt6::Widgets)
else()
  find_package(Qt5 REQUIRED COMPONENTS Widgets)
  set(QT_WIDGETS Qt5::Widgets)
endif()
find_package(visualization_msgs REQUIRED)
find_package(interactive_markers REQUIRED)
find_package(tf2 REQUIRED)
find_package(tf2_ros REQUIRED)
find_package(tf2_geometry_msgs REQUIRED)
find_package(rosidl_runtime_cpp REQUIRED)

set(CMAKE_INCLUDE_CURRENT_DIR ON)
set(CMAKE_CXX_STANDARD 17)

set(PANEL_HEADERS
        include/q_simulation_interfaces/simulation_panel.h
        include/q_simulation_interfaces/service_discovery.h
)

set(SOURCES src/simulation_widget.cpp src/simulation_panel.cpp src/service_discovery.cpp)

add_library(${PROJECT_NAME} SHARED ${SOURCES} ${PANEL_HEADERS})
if(simulation_interfaces_VERSION VERSION_GREATER_EQUAL 2.1)
  target_compile_definitions(${PROJECT_NAME} PRIVATE SIMULATION_INTERFACES_GE_2_1)
endif()
target_include_directories(${PROJECT_NAME} PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:include>
)
target_link_libraries(${PROJECT_NAME} PUBLIC
  ${QT_WIDGETS}
  rclcpp::rclcpp
  rclcpp_action::rclcpp_action
  ${simulation_interfaces_TARGETS}
  pluginlib::pluginlib
  rviz_common::rviz_common
  interactive_markers::interactive_markers
  ${visualization_msgs_TARGETS}
  tf2::tf2
  tf2_ros::tf2_ros
  tf2_geometry_msgs::tf2_geometry_msgs
  rosidl_runtime_cpp::rosidl_runtime_cpp
)

# Create standalone executable
add_executable(${PROJECT_NAME}_standalone src/standalone_main.cpp)
target_link_libraries(${PROJECT_NAME}_standalone PRIVATE ${PROJECT_NAME})

install(TARGETS ${PROJECT_NAME}
        EXPORT export_${PROJECT_NAME}
        ARCHIVE DESTINATION lib
        LIBRARY DESTINATION lib
        RUNTIME DESTINATION bin
)
install(TARGETS ${PROJECT_NAME}_standalone
        DESTINATION lib/${PROJECT_NAME}
)
install(DIRECTORY include/
        DESTINATION include
)

install(DIRECTORY icons/
        DESTINATION share/${PROJECT_NAME}/icons/classes
)

ament_export_include_directories(include)
ament_export_targets(export_${PROJECT_NAME})
pluginlib_export_plugin_description_file(rviz_common q_simulation_plugins.xml)

ament_package()

