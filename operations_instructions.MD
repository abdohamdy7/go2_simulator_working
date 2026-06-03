# Operations Instructions

This repo is a ROS 2 Jazzy workspace source tree for the Unitree Go1/Go2 Gazebo simulation.

The main launch entrypoint is:

```bash
ros2 launch gazebo_sim launch.py
```

That launch file starts Gazebo with `cafe.world`, waits briefly, then launches the robot, Gazebo bridges, Nav2, RViz, and the controller stack.

## Native ROS Launch

From the ROS workspace root:

```bash
cd /home/abdulrahman/go_sim
source /opt/ros/jazzy/setup.bash

rosdep update
rosdep install --from-paths src --ignore-src -r -y

colcon build --symlink-install
source install/local_setup.bash

export GZ_SIM_RESOURCE_PATH=$PWD/src/gazebo_sim/models:${GZ_SIM_RESOURCE_PATH}

ros2 launch gazebo_sim launch.py
```

The default active robot is `robot1`.

Robot spawn settings are in:

```bash
gazebo_sim/config/robots.yaml
```

## Docker Launch

From the Docker directory:

```bash
cd /home/abdulrahman/go_sim/src/docker
```

Build the image:

```bash
docker compose -f compose.yml build simulator
```

Allow Docker GUI access:

```bash
xhost +local:docker
```

Run the simulator:

```bash
docker compose -f compose.yml up simulator
```

The compose service is named `simulator`, and the Docker container is named:

```bash
go2_simulator
```

Open a shell inside the running container:

```bash
docker exec -it go2_simulator bash
```

Inside the container, source ROS before running ROS commands:

```bash
source /opt/ros/jazzy/setup.bash
source /root/ws/install/setup.bash
ros2 topic list --no-daemon
```

## Control The Robot

In a sourced ROS terminal, ask the robot to stand/walk:

```bash
ros2 service call /robot1/robot_behavior_command quadropted_msgs/srv/RobotBehaviorCommand "{command: 'walk'}"
```

Start keyboard teleoperation:

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r /cmd_vel:=/robot1/cmd_vel
```

You can also switch the robot mode manually:

```bash
ros2 topic pub /robot1/robot_mode quadropted_msgs/msg/RobotModeCommand "{mode: 'STAND', robot_id: 1}"
```

## Useful Checks

List topics inside Docker:

```bash
docker exec -it go2_simulator bash
source /opt/ros/jazzy/setup.bash
source /root/ws/install/setup.bash
ros2 topic list --no-daemon
```

Check launch arguments without starting the full simulator:

```bash
cd /home/abdulrahman/go_sim
source /opt/ros/jazzy/setup.bash
source install/local_setup.bash
export ROS_LOG_DIR=/tmp/ros_logs

ros2 launch gazebo_sim launch.py --show-args
```

## Troubleshooting

If `ros2` is not found inside Docker, source ROS:

```bash
source /opt/ros/jazzy/setup.bash
source /root/ws/install/setup.bash
```

If Docker reports no NVIDIA device driver, verify:

```bash
nvidia-smi
docker run --rm --gpus all ubuntu nvidia-smi
```

If ROS topics are visible inside Docker but not on the host, use the same DDS settings as the container:

```bash
source /opt/ros/jazzy/setup.bash
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
export ROS_DOMAIN_ID=0
export CYCLONEDDS_URI=file:///home/abdulrahman/go_sim/src/docker/cyclonedds.xml
ros2 topic list --no-daemon
```
