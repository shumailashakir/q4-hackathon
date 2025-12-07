# Chapter 4: Robot Simulation with Gazebo

## Overview

Gazebo is a powerful 3D robot simulator that provides accurate physics simulation, sensor integration, and realistic environments. For humanoid robotics in Physical AI, Gazebo allows you to test control algorithms, validate behaviors, and develop robot systems safely before deploying to hardware. In this chapter, you'll learn how to set up Gazebo, create robot models, simulate physics interactions, and develop complex simulation scenarios.

## 4.1 Gazebo Installation and Setup

### Installing Gazebo with ROS2

Gazebo Fortress (or newer) is recommended for ROS2 integration. The installation varies by operating system.

**Ubuntu/Debian (ROS2 Humble):**

```bash
# Install Gazebo
sudo apt update
sudo apt install ros-humble-gazebo-ros-pkgs

# Verify installation
gazebo --version

# Install additional tools
sudo apt install ros-humble-gazebo-plugins
sudo apt install ros-humble-gazebo-ros2-control
```

**From Source (for latest features):**

```bash
# Install dependencies
sudo apt install python3-vcstool python3-colcon-common-extensions

# Create workspace
mkdir -p ~/gazebo_ws/src
cd ~/gazebo_ws/src

# Clone Gazebo repositories
git clone https://github.com/gazebosim/gz-sim.git -b gz-sim7

# Build
cd ~/gazebo_ws
colcon build
```

### Workspace Setup

Create a proper ROS2 package for your Gazebo simulations:

```bash
# Create workspace
mkdir -p ~/robot_sim_ws/src
cd ~/robot_sim_ws/src

# Create package
ros2 pkg create --build-type ament_python humanoid_gazebo \
  --dependencies rclpy gazebo_ros sensor_msgs geometry_msgs

# Create directories
cd humanoid_gazebo
mkdir -p worlds models launch urdf config
```

### Directory Structure

```
humanoid_gazebo/
├── launch/
│   ├── gazebo_world.launch.py
│   └── spawn_robot.launch.py
├── models/
│   └── humanoid_robot/
│       ├── model.config
│       └── model.sdf
├── worlds/
│   ├── empty.world
│   └── obstacles.world
├── urdf/
│   └── humanoid.urdf
├── config/
│   └── controllers.yaml
└── package.xml
```

### Basic Launch File

Create `launch/gazebo_world.launch.py`:

```python
from launch import LaunchDescription
from launch.actions import ExecuteProcess, IncludeLaunchDescription
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch_ros.actions import Node
from ament_index_python.packages import get_package_share_directory
import os

def generate_launch_description():
    pkg_dir = get_package_share_directory('humanoid_gazebo')
    world_file = os.path.join(pkg_dir, 'worlds', 'empty.world')
    
    return LaunchDescription([
        # Launch Gazebo
        ExecuteProcess(
            cmd=['gazebo', '--verbose', world_file, '-s', 
                 'libgazebo_ros_init.so', '-s', 
                 'libgazebo_ros_factory.so'],
            output='screen'
        ),
        
        # ROS-Gazebo bridge
        Node(
            package='gazebo_ros',
            executable='gazebo_ros',
            name='gazebo_ros',
            output='screen'
        )
    ])
```

## 4.2 Creating Robot Models

### URDF for Gazebo

Enhance your URDF from Chapter 3 with Gazebo-specific tags:

```xml
<?xml version="1.0"?>
<robot name="humanoid_robot" xmlns:xacro="http://www.ros.org/wiki/xacro">
  
  <!-- Include Gazebo plugins -->
  <gazebo>
    <plugin name="gazebo_ros_control" filename="libgazebo_ros_control.so">
      <robotNamespace>/humanoid</robotNamespace>
    </plugin>
  </gazebo>

  <!-- Base Link -->
  <link name="base_link">
    <visual>
      <geometry>
        <box size="0.3 0.3 0.5"/>
      </geometry>
      <material name="blue">
        <color rgba="0.2 0.2 0.8 1"/>
      </material>
    </visual>
    
    <collision>
      <geometry>
        <box size="0.3 0.3 0.5"/>
      </geometry>
    </collision>
    
    <inertial>
      <mass value="50.0"/>
      <origin xyz="0 0 0" rpy="0 0 0"/>
      <inertia ixx="2.083" ixy="0.0" ixz="0.0"
               iyy="2.083" iyz="0.0" izz="1.125"/>
    </inertial>
  </link>

  <!-- Gazebo material for base_link -->
  <gazebo reference="base_link">
    <material>Gazebo/Blue</material>
    <mu1>0.8</mu1>
    <mu2>0.8</mu2>
    <kp>1000000.0</kp>
    <kd>100.0</kd>
  </gazebo>

  <!-- Right Leg -->
  <link name="right_thigh">
    <visual>
      <geometry>
        <cylinder radius="0.08" length="0.4"/>
      </geometry>
      <origin xyz="0 0 -0.2" rpy="0 0 0"/>
    </visual>
    <collision>
      <geometry>
        <cylinder radius="0.08" length="0.4"/>
      </geometry>
      <origin xyz="0 0 -0.2" rpy="0 0 0"/>
    </collision>
    <inertial>
      <mass value="8.0"/>
      <inertia ixx="0.107" ixy="0.0" ixz="0.0"
               iyy="0.107" iyz="0.0" izz="0.026"/>
    </inertial>
  </link>

  <joint name="right_hip_pitch" type="revolute">
    <parent link="base_link"/>
    <child link="right_thigh"/>
    <origin xyz="0.1 0 -0.25" rpy="0 0 0"/>
    <axis xyz="0 1 0"/>
    <limit lower="-1.57" upper="1.57" effort="150.0" velocity="2.0"/>
    <dynamics damping="0.7" friction="0.1"/>
  </joint>

  <!-- Joint transmission for control -->
  <transmission name="right_hip_pitch_trans">
    <type>transmission_interface/SimpleTransmission</type>
    <joint name="right_hip_pitch">
      <hardwareInterface>hardware_interface/EffortJointInterface</hardwareInterface>
    </joint>
    <actuator name="right_hip_motor">
      <mechanicalReduction>1</mechanicalReduction>
    </actuator>
  </transmission>

  <gazebo reference="right_hip_pitch">
    <implicitSpringDamper>true</implicitSpringDamper>
  </gazebo>

  <!-- Add more links and joints for complete robot... -->
  
  <!-- IMU Sensor -->
  <link name="imu_link">
    <inertial>
      <mass value="0.01"/>
      <inertia ixx="0.0001" ixy="0" ixz="0"
               iyy="0.0001" iyz="0" izz="0.0001"/>
    </inertial>
  </link>

  <joint name="imu_joint" type="fixed">
    <parent link="base_link"/>
    <child link="imu_link"/>
    <origin xyz="0 0 0.25" rpy="0 0 0"/>
  </joint>

  <!-- IMU Sensor Plugin -->
  <gazebo reference="imu_link">
    <sensor name="imu_sensor" type="imu">
      <always_on>true</always_on>
      <update_rate>100.0</update_rate>
      <plugin name="imu_plugin" filename="libgazebo_ros_imu_sensor.so">
        <ros>
          <namespace>/humanoid</namespace>
          <remapping>~/out:=imu/data</remapping>
        </ros>
        <initial_orientation_as_reference>false</initial_orientation_as_reference>
      </plugin>
    </sensor>
  </gazebo>

  <!-- Camera Sensor -->
  <link name="camera_link">
    <visual>
      <geometry>
        <box size="0.05 0.05 0.05"/>
      </geometry>
    </visual>
    <inertial>
      <mass value="0.1"/>
      <inertia ixx="0.0001" ixy="0" ixz="0"
               iyy="0.0001" iyz="0" izz="0.0001"/>
    </inertial>
  </link>

  <joint name="camera_joint" type="fixed">
    <parent link="base_link"/>
    <child link="camera_link"/>
    <origin xyz="0.15 0 0.25" rpy="0 0 0"/>
  </joint>

  <gazebo reference="camera_link">
    <sensor name="camera" type="camera">
      <camera>
        <horizontal_fov>1.047</horizontal_fov>
        <image>
          <width>640</width>
          <height>480</height>
        </image>
        <clip>
          <near>0.1</near>
          <far>100</far>
        </clip>
      </camera>
      <always_on>1</always_on>
      <update_rate>30</update_rate>
      <plugin name="camera_controller" filename="libgazebo_ros_camera.so">
        <ros>
          <namespace>/humanoid</namespace>
          <remapping>~/image_raw:=camera/image_raw</remapping>
        </ros>
      </plugin>
    </sensor>
  </gazebo>

</robot>
```

### SDF Format (Simulation Description Format)

SDF is Gazebo's native format with more features than URDF:

```xml
<?xml version="1.0"?>
<sdf version="1.8">
  <model name="humanoid_robot">
    <pose>0 0 1.0 0 0 0</pose>
    
    <link name="base_link">
      <pose>0 0 0 0 0 0</pose>
      
      <inertial>
        <mass>50.0</mass>
        <inertia>
          <ixx>2.083</ixx>
          <ixy>0</ixy>
          <ixz>0</ixz>
          <iyy>2.083</iyy>
          <iyz>0</iyz>
          <izz>1.125</izz>
        </inertia>
      </inertial>
      
      <collision name="base_collision">
        <geometry>
          <box>
            <size>0.3 0.3 0.5</size>
          </box>
        </geometry>
        <surface>
          <friction>
            <ode>
              <mu>0.8</mu>
              <mu2>0.8</mu2>
            </ode>
          </friction>
          <contact>
            <ode>
              <kp>1000000.0</kp>
              <kd>100.0</kd>
              <min_depth>0.001</min_depth>
            </ode>
          </contact>
        </surface>
      </collision>
      
      <visual name="base_visual">
        <geometry>
          <box>
            <size>0.3 0.3 0.5</size>
          </box>
        </geometry>
        <material>
          <ambient>0.2 0.2 0.8 1</ambient>
          <diffuse>0.2 0.2 0.8 1</diffuse>
          <specular>0.1 0.1 0.3 1</specular>
        </material>
      </visual>
      
      <!-- IMU Sensor in SDF -->
      <sensor name="imu_sensor" type="imu">
        <pose>0 0 0.25 0 0 0</pose>
        <always_on>1</always_on>
        <update_rate>100</update_rate>
        <imu>
          <angular_velocity>
            <x>
              <noise type="gaussian">
                <mean>0.0</mean>
                <stddev>0.009</stddev>
              </noise>
            </x>
            <y>
              <noise type="gaussian">
                <mean>0.0</mean>
                <stddev>0.009</stddev>
              </noise>
            </y>
            <z>
              <noise type="gaussian">
                <mean>0.0</mean>
                <stddev>0.009</stddev>
              </noise>
            </z>
          </angular_velocity>
          <linear_acceleration>
            <x>
              <noise type="gaussian">
                <mean>0.0</mean>
                <stddev>0.017</stddev>
              </noise>
            </x>
            <y>
              <noise type="gaussian">
                <mean>0.0</mean>
                <stddev>0.017</stddev>
              </noise>
            </y>
            <z>
              <noise type="gaussian">
                <mean>0.0</mean>
                <stddev>0.017</stddev>
              </noise>
            </z>
          </linear_acceleration>
        </imu>
      </sensor>
    </link>
    
    <!-- Add joints, links, and plugins -->
    
  </model>
</sdf>
```

### Model Configuration

Create `models/humanoid_robot/model.config`:

```xml
<?xml version="1.0"?>
<model>
  <name>Humanoid Robot</name>
  <version>1.0</version>
  <sdf version="1.8">model.sdf</sdf>
  
  <author>
    <name>Your Name</name>
    <email>your.email@example.com</email>
  </author>
  
  <description>
    A humanoid robot for Physical AI simulation
  </description>
</model>
```

## 4.3 Physics Simulation

### Gravity and World Physics

Configure physics in your world file `worlds/empty.world`:

```xml
<?xml version="1.0"?>
<sdf version="1.8">
  <world name="humanoid_world">
    
    <!-- Physics Engine Configuration -->
    <physics name="default_physics" type="ode">
      <max_step_size>0.001</max_step_size>
      <real_time_factor>1.0</real_time_factor>
      <real_time_update_rate>1000.0</real_time_update_rate>
      
      <gravity>0 0 -9.81</gravity>
      
      <!-- ODE solver parameters -->
      <ode>
        <solver>
          <type>quick</type>
          <iters>50</iters>
          <sor>1.3</sor>
        </solver>
        <constraints>
          <cfm>0.0</cfm>
          <erp>0.2</erp>
          <contact_max_correcting_vel>100.0</contact_max_correcting_vel>
          <contact_surface_layer>0.001</contact_surface_layer>
        </constraints>
      </ode>
    </physics>

    <!-- Scene Settings -->
    <scene>
      <ambient>0.4 0.4 0.4 1</ambient>
      <background>0.7 0.7 0.7 1</background>
      <shadows>true</shadows>
    </scene>

    <!-- Lighting -->
    <light name="sun" type="directional">
      <cast_shadows>true</cast_shadows>
      <pose>0 0 10 0 0 0</pose>
      <diffuse>0.8 0.8 0.8 1</diffuse>
      <specular>0.2 0.2 0.2 1</specular>
      <attenuation>
        <range>1000</range>
        <constant>0.9</constant>
        <linear>0.01</linear>
        <quadratic>0.001</quadratic>
      </attenuation>
      <direction>-0.5 0.1 -0.9</direction>
    </light>

    <!-- Ground Plane -->
    <model name="ground_plane">
      <static>true</static>
      <link name="link">
        <collision name="collision">
          <geometry>
            <plane>
              <normal>0 0 1</normal>
              <size>100 100</size>
            </plane>
          </geometry>
          <surface>
            <friction>
              <ode>
                <mu>1.0</mu>
                <mu2>1.0</mu2>
              </ode>
            </friction>
          </surface>
        </collision>
        <visual name="visual">
          <geometry>
            <plane>
              <normal>0 0 1</normal>
              <size>100 100</size>
            </plane>
          </geometry>
          <material>
            <ambient>0.8 0.8 0.8 1</ambient>
            <diffuse>0.8 0.8 0.8 1</diffuse>
          </material>
        </visual>
      </link>
    </model>

  </world>
</sdf>
```

### Collision Detection

Configure collision properties for realistic contact:

```xml
<collision name="foot_collision">
  <geometry>
    <box>
      <size>0.12 0.08 0.04</size>
    </box>
  </geometry>
  
  <surface>
    <!-- Friction coefficients -->
    <friction>
      <ode>
        <mu>1.5</mu>      <!-- Primary friction direction -->
        <mu2>1.5</mu2>    <!-- Secondary friction direction -->
        <slip1>0.0</slip1>
        <slip2>0.0</slip2>
      </ode>
    </friction>
    
    <!-- Contact physics -->
    <contact>
      <ode>
        <kp>1000000.0</kp>  <!-- Contact stiffness -->
        <kd>100.0</kd>       <!-- Contact damping -->
        <max_vel>0.01</max_vel>
        <min_depth>0.001</min_depth>
      </ode>
    </contact>
    
    <!-- Bounce (restitution) -->
    <bounce>
      <restitution_coefficient>0.0</restitution_coefficient>
      <threshold>0.01</threshold>
    </bounce>
  </surface>
</collision>
```

### Sensor Simulation

**LIDAR Sensor:**

```xml
<sensor name="lidar" type="ray">
  <pose>0 0 0.3 0 0 0</pose>
  <ray>
    <scan>
      <horizontal>
        <samples>360</samples>
        <resolution>1</resolution>
        <min_angle>-3.14159</min_angle>
        <max_angle>3.14159</max_angle>
      </horizontal>
    </scan>
    <range>
      <min>0.1</min>
      <max>30.0</max>
      <resolution>0.01</resolution>
    </range>
    <noise>
      <type>gaussian</type>
      <mean>0.0</mean>
      <stddev>0.01</stddev>
    </noise>
  </ray>
  <always_on>1</always_on>
  <update_rate>10</update_rate>
  <plugin name="lidar_controller" filename="libgazebo_ros_ray_sensor.so">
    <ros>
      <namespace>/humanoid</namespace>
      <remapping>~/out:=scan</remapping>
    </ros>
    <output_type>sensor_msgs/LaserScan</output_type>
    <frame_name>lidar_link</frame_name>
  </plugin>
</sensor>
```

**Force/Torque Sensor:**

```xml
<gazebo>
  <plugin name="ft_sensor" filename="libgazebo_ros_ft_sensor.so">
    <ros>
      <namespace>/humanoid</namespace>
      <remapping>~/out:=right_foot/wrench</remapping>
    </ros>
    <update_rate>100.0</update_rate>
    <joint_name>right_ankle</joint_name>
    <frame_name>right_foot</frame_name>
  </plugin>
</gazebo>
```

## 4.4 Robot Simulation Scenarios

### Scenario 1: Basic Walking

Create a controller node for walking simulation:

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import JointState
from geometry_msgs.msg import Wrench
from std_msgs.msg import Header
import math

class WalkingController(Node):
    def __init__(self):
        super().__init__('walking_controller')
        
        # Publishers
        self.joint_pub = self.create_publisher(
            JointState, 
            '/humanoid/joint_commands', 
            10
        )
        
        # Subscribers
        self.imu_sub = self.create_subscription(
            Imu,
            '/humanoid/imu/data',
            self.imu_callback,
            10
        )
        
        self.ft_sub = self.create_subscription(
            Wrench,
            '/humanoid/right_foot/wrench',
            self.force_callback,
            10
        )
        
        # Walking parameters
        self.phase = 0.0
        self.step_height = 0.05
        self.step_length = 0.1
        self.frequency = 1.0  # Hz
        
        # State
        self.orientation = [0.0, 0.0, 0.0, 1.0]  # quaternion
        self.ground_contact = False
        
        # Timer
        self.timer = self.create_timer(0.01, self.walking_gait)
    
    def imu_callback(self, msg):
        self.orientation = [
            msg.orientation.x,
            msg.orientation.y,
            msg.orientation.z,
            msg.orientation.w
        ]
        
        # Check for fall detection
        roll, pitch, yaw = self.quaternion_to_euler(self.orientation)
        if abs(roll) > 0.5 or abs(pitch) > 0.5:
            self.get_logger().warn('Robot is falling!')
    
    def force_callback(self, msg):
        # Check ground contact
        force_z = msg.force.z
        self.ground_contact = force_z > 10.0  # Threshold in Newtons
    
    def walking_gait(self):
        msg = JointState()
        msg.header = Header()
        msg.header.stamp = self.get_clock().now().to_msg()
        
        # Joint names for bipedal robot
        msg.name = [
            'right_hip_pitch', 'right_hip_roll', 'right_knee', 'right_ankle',
            'left_hip_pitch', 'left_hip_roll', 'left_knee', 'left_ankle'
        ]
        
        # Generate walking trajectory
        t = self.phase
        
        # Right leg (support phase when sin(t) < 0)
        right_hip = -0.3 * math.sin(t)
        right_knee = 0.5 * max(0, math.sin(t))
        right_ankle = -0.2 * math.sin(t)
        
        # Left leg (swing phase when sin(t) > 0)
        left_hip = -0.3 * math.sin(t + math.pi)
        left_knee = 0.5 * max(0, math.sin(t + math.pi))
        left_ankle = -0.2 * math.sin(t + math.pi)
        
        msg.position = [
            right_hip, 0.0, right_knee, right_ankle,
            left_hip, 0.0, left_knee, left_ankle
        ]
        
        self.joint_pub.publish(msg)
        
        # Update phase
        self.phase += 2 * math.pi * self.frequency * 0.01
        if self.phase > 2 * math.pi:
            self.phase -= 2 * math.pi
    
    def quaternion_to_euler(self, q):
        """Convert quaternion to euler angles (roll, pitch, yaw)"""
        x, y, z, w = q
        
        roll = math.atan2(2*(w*x + y*z), 1 - 2*(x*x + y*y))
        pitch = math.asin(2*(w*y - z*x))
        yaw = math.atan2(2*(w*z + x*y), 1 - 2*(y*y + z*z))
        
        return roll, pitch, yaw

def main(args=None):
    rclpy.init(args=args)
    controller = WalkingController()
    rclpy.spin(controller)
    controller.destroy_node()
    rclpy.shutdown()
```

### Scenario 2: Obstacle Avoidance

World with obstacles `worlds/obstacles.world`:

```xml
<?xml version="1.0"?>
<sdf version="1.8">
  <world name="obstacle_world">
    
    <include>
      <uri>model://ground_plane</uri>
    </include>
    
    <include>
      <uri>model://sun</uri>
    </include>
    
    <!-- Obstacle 1: Box -->
    <model name="box_obstacle">
      <pose>2 0 0.5 0 0 0</pose>
      <static>true</static>
      <link name="link">
        <collision name="collision">
          <geometry>
            <box>
              <size>0.5 0.5 1.0</size>
            </box>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <box>
              <size>0.5 0.5 1.0</size>
            </box>
          </geometry>
          <material>
            <ambient>0.8 0.2 0.2 1</ambient>
            <diffuse>0.8 0.2 0.2 1</diffuse>
          </material>
        </visual>
      </link>
    </model>
    
    <!-- Obstacle 2: Cylinder -->
    <model name="cylinder_obstacle">
      <pose>3 2 0.5 0 0 0</pose>
      <static>true</static>
      <link name="link">
        <collision name="collision">
          <geometry>
            <cylinder>
              <radius>0.3</radius>
              <length>1.0</length>
            </cylinder>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <cylinder>
              <radius>0.3</radius>
              <length>1.0</length>
            </cylinder>
          </geometry>
          <material>
            <ambient>0.2 0.8 0.2 1</ambient>
            <diffuse>0.2 0.8 0.2 1</diffuse>
          </material>
        </visual>
      </link>
    </model>
    
    <!-- Obstacle 3: Stairs -->
    <model name="stairs">
      <pose>5 0 0 0 0 0</pose>
      <static>true</static>
      
      <link name="step1">
        <pose>0 0 0.05 0 0 0</pose>
        <collision name="collision">
          <geometry>
            <box>
              <size>1.0 0.3 0.1</size>
            </box>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <box>
              <size>1.0 0.3 0.1</size>
            </box>
          </geometry>
        </visual>
      </link>
      
      <link name="step2">
        <pose>0 0.3 0.15 0 0 0</pose>
        <collision name="collision">
          <geometry>
            <box>
              <size>1.0 0.3 0.2</size>
            </box>
          </geometry>
        </collision>
        <visual name="visual">
          <geometry>
            <box>
              <size>1.0 0.3 0.2</size>
            </box>
          </geometry>
        </visual>
      </link>
      
      <!-- Add more steps -->
    </model>
    
  </world>
</sdf>
```

Obstacle avoidance controller:

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import LaserScan, JointState
from geometry_msgs.msg import Twist
import numpy as np

class ObstacleAvoider(Node):
    def __init__(self):
        super().__init__('obstacle_avoider')
        
        # Subscribers
        self.scan_sub = self.create_subscription(
            LaserScan,
            '/humanoid/scan',
            self.scan_callback,
            10
        )
        
        # Publishers
        self.cmd_pub = self.create_publisher(
            Twist,
            '/humanoid/cmd_vel',
            10
        )
        
        # State
        self.obstacle_detected = False
        self.min_distance = float('inf')
        self.obstacle_angle = 0.0
        
        # Parameters
        self.safe_distance = 0.5  # meters
        self.max_linear_vel = 0.3
        self.max_angular_vel = 0.5
        
        # Timer for control
        self.timer = self.create_timer(0.1, self.control_loop)
    
    def scan_callback(self, msg):
        ranges = np.array(msg.ranges)
        ranges[ranges == 0] = float('inf')  # Ignore invalid readings
        
        self.min_distance = np.min(ranges)
        min_idx = np.argmin(ranges)
        
        self.obstacle_angle = msg.angle_min + min_idx * msg.angle_increment
        self.obstacle_detected = self.min_distance < self.safe_distance
        
        if self.obstacle_detected:
            self.get_logger().info(
                f'Obstacle detected at {self.min_distance:.2f}m, '
                f'angle {np.degrees(self.obstacle_angle):.1f}°'
            )
    
    def control_loop(self):
        cmd = Twist()
        
        if self.obstacle_detected:
            # Reactive obstacle avoidance
            # Turn away from obstacle
            cmd.linear.x = 0.1  # Slow forward speed
            
            # Turn in opposite direction of obstacle
            if self.obstacle_angle > 0:
                cmd.angular.z = -self.max_angular_vel
            else:
                cmd.angular.z = self.max_angular_vel
        else:
            # Normal forward motion
            cmd.linear.x = self.max_linear_vel
            cmd.angular.z = 0.0
        
        self.cmd_pub.publish(cmd)

def main(args=None):
    rclpy.init(args=args)
    avoider = ObstacleAvoider()
    rclpy.spin(avoider)
    avoider.destroy_node()
    rclpy.shutdown()
```

### Scenario 3: Terrain Adaptation

```python
class TerrainAdaptationController(Node):
    def __init__(self):
        super().__init__('terrain_controller')
        
        # Subscribe to foot force sensors
        self.right_ft_sub = self.create_subscription(
            Wrench, '/humanoid/right_foot/wrench',
            self.right_foot_callback, 10
        )
        self.left_ft_sub = self.create_subscription(
            Wrench, '/humanoid/left_foot/wrench',
            self.left_foot_callback, 10
        )
        
        # Subscribe to IMU
        self.imu_sub = self.create_subscription(
            Imu, '/humanoid/imu/data',
            self.imu_callback, 10
        )
        
        # Joint command publisher
        self.joint_pub = self.create_publisher(
            JointState, '/humanoid/joint_commands', 10
        )
        
        # Terrain state
        self.terrain_slope = 0.0
        self.right_contact = False
        self.left_contact = False
        
        self.timer = self.create_timer(0.01, self.adapt_gait)
    
    def right_foot_callback(self, msg):
        self.right_contact = msg.force.z > 50.0
    
    def left_foot_callback(self, msg):
        self.left_contact = msg.force.z > 50.0
    
    def imu_callback(self, msg):
        # Estimate terrain slope from IMU
        roll, pitch, _ = self.quaternion_to_euler([
            msg.orientation.x,
            msg.orientation.y,
            msg.orientation.z,
            msg.orientation.w
        ])
        self.terrain_slope = pitch
    
    def adapt_gait(self):
        msg = JointState()
        msg.header.stamp = self.get_clock().now().to_msg()
        msg.name = ['right_hip_pitch', 'left_hip_pitch', 
                    'right_knee', 'left_knee']
        
        # Adjust hip angles based on terrain slope
        hip_offset = self.terrain_slope * 0.5
        
        # Increase knee bend on slopes
        knee_offset = abs(self.terrain_slope) * 0.3
        
        msg.position = [
            hip_offset, -hip_offset,
            knee_offset, knee_offset
        ]
        
        self.joint_pub.publish(msg)
```

## Exercises

### Exercise 1: Create a Gazebo World with Obstacles

**Objective:** Build a custom simulation environment with various obstacles for robot navigation.

**Requirements:**
1. Create a world file with at least 5 different obstacles
2. Include varied terrain (flat ground, slopes, stairs)
3. Add proper lighting and textures
4. Include physics configuration

**Starter template** (`worlds/custom_obstacles.world`):

```xml
<?xml version="1.0"?>
<sdf version="1.8">
  <world name="custom_world">
    
    <!-- TODO: Add physics configuration -->
    <physics name="default_physics" type="ode">
      <!-- Configure physics parameters -->
    </physics>
    
    <!-- TODO: Add ground plane -->
    
    <!-- TODO: Add lighting -->
    
    <!-- TODO: Obstacle 1 - Create a wall -->
    <model name="wall_obstacle">
      <!-- Add pose, links, collision, visual -->
    </model>
    
    <!-- TODO: Obstacle 2 - Create a ramp -->
    
    <!-- TODO: Obstacle 3 - Create scattered boxes -->
    
    <!-- TODO: Obstacle 4 - Create a narrow passage -->
    
    <!-- TODO: Obstacle 5 - Create uneven terrain -->
    
  </world>
</sdf>
```

**Tasks:**
1. Design obstacle positions to create a challenging course
2. Add color-coded obstacles (easy=green, medium=yellow, hard=red)
3. Include at least one dynamic obstacle (moving platform)
4. Test physics with different friction coefficients

**Launch the world:**
```bash
ros2 launch humanoid_gazebo gazebo_world.launch.py world:=custom_obstacles
```

**Expected features:**
- Obstacles spawn correctly
- Collisions work properly
- Robot can navigate through the environment
- Realistic physics interactions

### Exercise 2: Humanoid Walking and Obstacle Avoidance

**Objective:** Implement a complete walking controller with obstacle detection and avoidance.

**Requirements:**
1. Implement stable bipedal walking
2. Integrate LIDAR for obstacle detection
3. Create reactive avoidance behaviors
4. Add fall detection and recovery

**Starter code:**

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import JointState, LaserScan, Imu
from geometry_msgs.msg import Twist
from std_msgs.msg import Header
import math
import numpy as np

class HumanoidNavigator(Node):
    def __init__(self):
        super().__init__('humanoid_navigator')
        
        # TODO: Create publishers
        self.joint_pub = self.create_publisher(JointState, '/humanoid/joint_commands', 10)
        self.vel_pub = self.create_publisher(Twist, '/humanoid/cmd_vel', 10)
        
        # TODO: Create subscribers
        # - LaserScan subscriber
        # - IMU subscriber
        # - Force/torque subscribers for feet
        
        # State variables
        self.walking_phase = 0.0
        self.is_walking = True
        self.obstacle_ahead = False
        self.min_obstacle_distance = float('inf')
        
        # Walking parameters
        self.step_frequency = 1.0  # Hz
        self.step_length = 0.1     # meters
        self.step_height = 0.05    # meters
        
        # Safety thresholds
        self.obstacle_threshold = 0.5  # meters
        self.fall_angle_threshold = 0.3  # radians
        
        # TODO: Create timer for main control loop
        
    def scan_callback(self, msg):
        """Process LIDAR data for obstacle detection"""
        # TODO: Find minimum distance to obstacles
        # TODO: Determine if path is clear
        # TODO: Calculate avoidance direction
        pass
    
    def imu_callback(self, msg):
        """Monitor robot balance"""
        # TODO: Extract orientation
        # TODO: Check for falling condition
        # TODO: Trigger emergency stop if needed
        pass
    
    def generate_walking_gait(self):
        """Generate joint trajectories for walking"""
        msg = JointState()
        msg.header = Header()
        msg.header.stamp = self.get_clock().now().to_msg()
        
        # TODO: Define joint names
        msg.name = []
        
        # TODO: Calculate joint angles based on walking phase
        # Use sinusoidal patterns for smooth motion
        # Consider:
        # - Hip pitch/roll for leg swing
        # - Knee flexion for ground clearance
        # - Ankle control for foot placement
        
        t = self.walking_phase
        
        # TODO: Implement gait generation
        msg.position = []
        
        return msg
    
    def avoid_obstacle(self):
        """Calculate avoidance maneuver"""
        cmd = Twist()
        
        # TODO: Implement avoidance logic
        # If obstacle detected:
        #   - Slow down
        #   - Turn away from obstacle
        # Else:
        #   - Continue forward
        
        return cmd
    
    def control_loop(self):
        """Main control loop"""
        # TODO: Check if walking should continue
        
        # TODO: Generate walking commands
        joint_cmd = self.generate_walking_gait()
        
        # TODO: Check for obstacles and adjust
        vel_cmd = self.avoid_obstacle()
        
        # TODO: Publish commands
        
        # TODO: Update walking phase
        self.walking_phase += 2 * math.pi * self.step_frequency * 0.01

def main(args=None):
    rclpy.init(args=args)
    navigator = HumanoidNavigator()
    
    try:
        rclpy.spin(navigator)
    except KeyboardInterrupt:
        pass
    finally:
        navigator.destroy_node()
        rclpy.shutdown()

if __name__ == '__main__':
    main()
```

**Testing procedure:**
1. Launch Gazebo with obstacle world
2. Spawn humanoid robot
3. Start walking controller
4. Observe robot navigating around obstacles

**Success criteria:**
- Robot maintains stable walking gait
- Detects obstacles at least 0.5m ahead
- Successfully avoids collisions
- Recovers balance after perturbations
- Completes obstacle course in under 2 minutes

**Bonus challenges:**
- Implement path planning for complex environments
- Add dynamic obstacle prediction
- Create smooth transitions between walking and turning
- Implement stairs climbing capability

## Summary

In this chapter, you learned:
- How to install and configure Gazebo for robot simulation
- Creating robot models using URDF and SDF formats
- Configuring physics engines, collisions, and sensors
- Building realistic simulation environments
- Implementing walking controllers with obstacle avoidance

Key takeaways:
- Simulation is essential for safe robot development
- Proper physics configuration affects realism
- Sensor integration enables intelligent behaviors
- Gazebo provides a complete testing platform before hardware deployment

## Additional Resources

- [Gazebo Documentation](https://gazebosim.org/docs)
- [ROS2-Gazebo Integration](https://github.com/ros-simulation/gazebo_ros_pkgs)
- [SDF Format Specification](http://sdformat.org/)
- [Gazebo Models Database](https://app.gazebosim.org/fuel/models)
- [Physics Engine Tuning Guide](https://classic.gazebosim.org/tutorials?tut=physics_params)
-