FROM ros:humble-ros-base-jammy

ENV DEBIAN_FRONTEND=noninteractive
ENV ROS_DISTRO=humble

# Install Gazebo Classic, Nav2, SLAM, and development tools
RUN apt-get update && apt-get install -y --no-install-recommends \
    ros-humble-gazebo-ros-pkgs \
    ros-humble-gazebo-ros2-control \
    ros-humble-navigation2 \
    ros-humble-nav2-bringup \
    ros-humble-slam-toolbox \
    ros-humble-robot-localization \
    ros-humble-joint-state-publisher \
    ros-humble-joint-state-publisher-gui \
    ros-humble-robot-state-publisher \
    ros-humble-xacro \
    ros-humble-ros2-control \
    ros-humble-ros2-controllers \
    ros-humble-rmw-cyclonedds-cpp \
    ros-humble-rosidl-generator-dds-idl \
    ros-humble-teleop-twist-keyboard \
    ros-humble-rviz2 \
    ros-humble-tf2-tools \
    ros-humble-tf-transformations \
    libyaml-cpp-dev \
    python3-colcon-common-extensions \
    python3-rosdep \
    python3-pip \
    git \
    wget \
    curl \
    vim \
    && rm -rf /var/lib/apt/lists/*

# Set up workspace
RUN mkdir -p /ros2_ws/src
WORKDIR /ros2_ws

# Clone Go2 Nav2 simulation packages (CHAMP-based)
RUN cd /ros2_ws/src && \
    git clone https://github.com/arjun-sadananda/go2_nav2_ros2.git

# Clone official Unitree ROS2 package (for real robot communication later)
RUN cd /ros2_ws/src && \
    git clone https://github.com/unitreerobotics/unitree_ros2.git

# Clone official Unitree robot models
RUN cd /ros2_ws/src && \
    git clone https://github.com/unitreerobotics/unitree_model.git

# Install any missing rosdep dependencies
RUN apt-get update && \
    rosdep update --rosdistro=humble || true && \
    rosdep install --from-paths src --ignore-src -r -y || true && \
    rm -rf /var/lib/apt/lists/*

# Build the Go2 navigation workspace
RUN /bin/bash -c "source /opt/ros/humble/setup.bash && \
    cd /ros2_ws && \
    colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release 2>&1 || true"

# Set up environment
RUN echo 'source /opt/ros/humble/setup.bash' >> /root/.bashrc && \
    echo 'source /ros2_ws/install/setup.bash 2>/dev/null' >> /root/.bashrc && \
    echo 'export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp' >> /root/.bashrc && \
    echo 'export GAZEBO_MODEL_PATH=/ros2_ws/src/go2_nav2_ros2/aws-robomaker-small-warehouse-world/models:$GAZEBO_MODEL_PATH' >> /root/.bashrc

ENTRYPOINT ["/ros_entrypoint.sh"]
CMD ["bash"]
