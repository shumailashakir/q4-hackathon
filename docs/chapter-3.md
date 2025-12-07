# Chapter 3: ROS2 Basics

## Overview

Robot Operating System 2 (ROS2) is the next-generation middleware framework for building robot applications in Physical AI. Unlike its predecessor ROS1, ROS2 is designed for production environments with improved real-time performance, security, and cross-platform support. In this chapter, you'll learn the fundamental concepts of ROS2 and how to use it to control robots, particularly humanoid systems.

## 3.1 ROS2 Architecture

### Nodes

A **node** is the fundamental building block in ROS2 - it's an executable process that performs a specific task. Nodes communicate with each other to create complex robot behaviors.

**Key characteristics:**
- Each node runs independently
- Nodes can be written in Python, C++, or other supported languages
- A robot system typically consists of multiple nodes (sensor drivers, controllers, planners, etc.)

```python
import rclpy
from rclpy.node import Node

class MinimalNode(Node):
    def __init__(self):
        super().__init__('minimal_node')
        self.get_logger().info('Node has been started!')

def main(args=None):
    rclpy.init(args=args)
    node = MinimalNode()
    rclpy.spin(node)
    rclpy.shutdown()
```

### Topics

**Topics** enable asynchronous, many-to-many communication between nodes using a publish-subscribe pattern.

**How topics work:**
- **Publishers** send messages to a topic
- **Subscribers** receive messages from a topic
- Multiple nodes can publish/subscribe to the same topic
- Messages are typed (e.g., `sensor_msgs/Image`, `geometry_msgs/Twist`)

```python
from std_msgs.msg import String

class PublisherNode(Node):
    def __init__(self):
        super().__init__('publisher_node')
        self.publisher = self.create_publisher(String, 'robot_status', 10)
        self.timer = self.create_timer(1.0, self.publish_message)
    
    def publish_message(self):
        msg = String()
        msg.data = 'Robot is operational'
        self.publisher.publish(msg)
```

### Services

**Services** provide synchronous, request-reply communication for tasks that require immediate responses.

**When to use services:**
- Configuration changes
- Triggering specific actions
- Querying robot state
- Operations that need confirmation

```python
from example_interfaces.srv import AddTwoInts

class ServiceNode(Node):
    def __init__(self):
        super().__init__('service_node')
        self.srv = self.create_service(
            AddTwoInts, 
            'add_two_ints', 
            self.add_callback
        )
    
    def add_callback(self, request, response):
        response.sum = request.a + request.b
        return response
```

### Actions

**Actions** are for long-running tasks that need feedback and can be preempted (like moving a robot to a goal position).

## 3.2 ROS2 Python Interface (rclpy)

The `rclpy` library is the Python client library for ROS2. It provides the API for creating nodes, publishers, subscribers, and more.

### Basic Node Structure

```python
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist

class RobotController(Node):
    def __init__(self):
        super().__init__('robot_controller')
        
        # Create publisher
        self.cmd_vel_pub = self.create_publisher(
            Twist, 
            '/cmd_vel', 
            10
        )
        
        # Create subscriber
        self.sensor_sub = self.create_subscription(
            LaserScan,
            '/scan',
            self.sensor_callback,
            10
        )
        
        # Create timer
        self.timer = self.create_timer(0.1, self.control_loop)
    
    def sensor_callback(self, msg):
        # Process sensor data
        self.get_logger().info(f'Received scan with {len(msg.ranges)} points')
    
    def control_loop(self):
        # Send velocity commands
        cmd = Twist()
        cmd.linear.x = 0.5
        cmd.angular.z = 0.1
        self.cmd_vel_pub.publish(cmd)

def main(args=None):
    rclpy.init(args=args)
    controller = RobotController()
    
    try:
        rclpy.spin(controller)
    except KeyboardInterrupt:
        pass
    finally:
        controller.destroy_node()
        rclpy.shutdown()

if __name__ == '__main__':
    main()
```

### Common Message Types

| Message Type | Package | Use Case |
|--------------|---------|----------|
| `Twist` | `geometry_msgs` | Velocity commands |
| `Pose` | `geometry_msgs` | Position and orientation |
| `Image` | `sensor_msgs` | Camera data |
| `Imu` | `sensor_msgs` | Inertial measurement unit |
| `JointState` | `sensor_msgs` | Joint positions/velocities |
| `LaserScan` | `sensor_msgs` | LIDAR data |

## 3.3 URDF: Unified Robot Description Format

URDF is an XML format for describing robot kinematics, dynamics, and visual properties. It's essential for simulation and visualization.

### Basic URDF Structure

```xml
<?xml version="1.0"?>
<robot name="humanoid_robot">
  
  <!-- Base Link -->
  <link name="base_link">
    <visual>
      <geometry>
        <box size="0.3 0.3 0.5"/>
      </geometry>
      <material name="blue">
        <color rgba="0 0 0.8 1"/>
      </material>
    </visual>
    <collision>
      <geometry>
        <box size="0.3 0.3 0.5"/>
      </geometry>
    </collision>
    <inertial>
      <mass value="50"/>
      <inertia ixx="1.0" ixy="0.0" ixz="0.0" 
               iyy="1.0" iyz="0.0" izz="1.0"/>
    </inertial>
  </link>

  <!-- Right Arm Link -->
  <link name="right_arm">
    <visual>
      <geometry>
        <cylinder radius="0.05" length="0.6"/>
      </geometry>
    </visual>
    <inertial>
      <mass value="3"/>
      <inertia ixx="0.1" ixy="0.0" ixz="0.0"
               iyy="0.1" iyz="0.0" izz="0.01"/>
    </inertial>
  </link>

  <!-- Shoulder Joint -->
  <joint name="right_shoulder" type="revolute">
    <parent link="base_link"/>
    <child link="right_arm"/>
    <origin xyz="0.2 0 0.2" rpy="0 0 0"/>
    <axis xyz="0 1 0"/>
    <limit lower="-1.57" upper="1.57" effort="100" velocity="1.0"/>
  </joint>

</robot>
```

### Key URDF Components

**Links** represent rigid bodies with:
- Visual properties (appearance)
- Collision geometry
- Inertial properties (mass, inertia)

**Joints** connect links and define:
- Joint type (revolute, prismatic, fixed, continuous)
- Axis of rotation/translation
- Position limits and dynamics

### Loading URDF in ROS2

```python
from ament_index_python.packages import get_package_share_directory
import os

def get_urdf_path():
    package_dir = get_package_share_directory('my_robot_description')
    urdf_file = os.path.join(package_dir, 'urdf', 'robot.urdf')
    return urdf_file
```

## 3.4 Controlling a Humanoid Robot

### Example: Simple Humanoid Controller

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import JointState
from std_msgs.msg import Header
import math

class HumanoidController(Node):
    def __init__(self):
        super().__init__('humanoid_controller')
        
        # Publisher for joint commands
        self.joint_pub = self.create_publisher(
            JointState,
            '/joint_commands',
            10
        )
        
        # Timer for control loop
        self.timer = self.create_timer(0.01, self.control_loop)
        self.time = 0.0
        
        # Define joint names
        self.joint_names = [
            'right_shoulder_pitch',
            'right_shoulder_roll',
            'right_elbow',
            'left_shoulder_pitch',
            'left_shoulder_roll',
            'left_elbow',
            'right_hip_pitch',
            'right_knee',
            'left_hip_pitch',
            'left_knee'
        ]
    
    def control_loop(self):
        # Create joint state message
        joint_msg = JointState()
        joint_msg.header = Header()
        joint_msg.header.stamp = self.get_clock().now().to_msg()
        joint_msg.name = self.joint_names
        
        # Generate sinusoidal motion for arms
        joint_msg.position = [
            math.sin(self.time),           # right_shoulder_pitch
            0.0,                            # right_shoulder_roll
            math.cos(self.time) * 0.5,     # right_elbow
            math.sin(self.time + math.pi), # left_shoulder_pitch
            0.0,                            # left_shoulder_roll
            math.cos(self.time + math.pi) * 0.5,  # left_elbow
            0.0, 0.0, 0.0, 0.0             # legs
        ]
        
        self.joint_pub.publish(joint_msg)
        self.time += 0.01

def main(args=None):
    rclpy.init(args=args)
    controller = HumanoidController()
    rclpy.spin(controller)
    controller.destroy_node()
    rclpy.shutdown()
```

### Walking Gait Example

```python
class HumanoidWalker(Node):
    def __init__(self):
        super().__init__('humanoid_walker')
        self.joint_pub = self.create_publisher(JointState, '/joint_commands', 10)
        self.timer = self.create_timer(0.02, self.walking_gait)
        self.phase = 0.0
        
    def walking_gait(self):
        msg = JointState()
        msg.header.stamp = self.get_clock().now().to_msg()
        msg.name = ['right_hip_pitch', 'right_knee', 'left_hip_pitch', 'left_knee']
        
        # Simple walking pattern
        right_hip = 0.3 * math.sin(self.phase)
        right_knee = max(0, 0.4 * math.sin(self.phase))
        left_hip = 0.3 * math.sin(self.phase + math.pi)
        left_knee = max(0, 0.4 * math.sin(self.phase + math.pi))
        
        msg.position = [right_hip, right_knee, left_hip, left_knee]
        self.joint_pub.publish(msg)
        
        self.phase += 0.05
        if self.phase > 2 * math.pi:
            self.phase = 0.0
```

## Exercises

### Exercise 1: Robot Arm Controller

**Objective:** Write a ROS2 node that moves a robot arm through a predefined trajectory.

**Requirements:**
1. Create a node named `arm_controller`
2. Publish to `/arm_joint_commands` topic
3. Move the arm through these positions:
   - Position 1: shoulder=0°, elbow=0°
   - Position 2: shoulder=45°, elbow=90°
   - Position 3: shoulder=90°, elbow=45°
   - Position 4: Return to Position 1
4. Hold each position for 2 seconds

**Starter code:**

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import JointState
from std_msgs.msg import Header

class ArmController(Node):
    def __init__(self):
        super().__init__('arm_controller')
        
        # TODO: Create publisher for joint commands
        
        # TODO: Create timer for control loop
        
        # Define waypoints
        self.waypoints = [
            [0.0, 0.0],           # Position 1
            [0.785, 1.57],        # Position 2 (45°, 90° in radians)
            [1.57, 0.785],        # Position 3
            [0.0, 0.0]            # Back to Position 1
        ]
        self.current_waypoint = 0
        self.hold_time = 0.0
        
    def control_loop(self):
        # TODO: Implement waypoint following
        # Hint: Use self.get_clock().now() for timing
        pass

def main(args=None):
    rclpy.init(args=args)
    controller = ArmController()
    rclpy.spin(controller)
    controller.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

**Expected output:**
```
[INFO] [arm_controller]: Moving to waypoint 0: [0.0, 0.0]
[INFO] [arm_controller]: Holding position...
[INFO] [arm_controller]: Moving to waypoint 1: [0.785, 1.57]
...
```

### Exercise 2: IMU Data Publisher

**Objective:** Create a topic to publish sensor data from an Inertial Measurement Unit (IMU).

**Requirements:**
1. Create a node named `imu_publisher`
2. Publish to `/imu/data` topic using `sensor_msgs/Imu` message type
3. Simulate IMU data with:
   - Linear acceleration (m/s²)
   - Angular velocity (rad/s)
   - Orientation (quaternion)
4. Publish at 100 Hz
5. Add Gaussian noise to simulate real sensor behavior

**Starter code:**

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Imu
from std_msgs.msg import Header
import math
import random

class ImuPublisher(Node):
    def __init__(self):
        super().__init__('imu_publisher')
        
        # TODO: Create publisher
        
        # TODO: Create timer (100 Hz = 0.01 seconds)
        
        self.time = 0.0
        
    def publish_imu_data(self):
        msg = Imu()
        msg.header = Header()
        msg.header.stamp = self.get_clock().now().to_msg()
        msg.header.frame_id = 'imu_link'
        
        # TODO: Simulate accelerometer data (m/s²)
        # Hint: Add gravity (9.81) and small oscillations
        msg.linear_acceleration.x = 0.0 + self.add_noise(0.1)
        msg.linear_acceleration.y = 0.0 + self.add_noise(0.1)
        msg.linear_acceleration.z = 9.81 + self.add_noise(0.1)
        
        # TODO: Simulate gyroscope data (rad/s)
        msg.angular_velocity.x = self.add_noise(0.01)
        msg.angular_velocity.y = self.add_noise(0.01)
        msg.angular_velocity.z = self.add_noise(0.01)
        
        # TODO: Simulate orientation (quaternion)
        # Start with identity quaternion
        msg.orientation.w = 1.0
        msg.orientation.x = 0.0
        msg.orientation.y = 0.0
        msg.orientation.z = 0.0
        
        # TODO: Publish the message
        
        self.time += 0.01
    
    def add_noise(self, stddev):
        """Add Gaussian noise"""
        return random.gauss(0, stddev)

def main(args=None):
    rclpy.init(args=args)
    publisher = ImuPublisher()
    rclpy.spin(publisher)
    publisher.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

**Verification:**

Run your node and check the published data:
```bash
ros2 run my_package imu_publisher

# In another terminal:
ros2 topic echo /imu/data
ros2 topic hz /imu/data  # Should show ~100 Hz
```

### Bonus Challenge

Combine both exercises: Create a system where the IMU data affects the arm movement. For example, if the IMU detects a tilt, the arm compensates to maintain balance.

## Summary

In this chapter, you learned:
- ROS2 architecture fundamentals (nodes, topics, services)
- How to use rclpy to create Python nodes
- URDF format for robot description
- Basic humanoid robot control strategies
- How to publish sensor data and joint commands

In the next chapter, we'll explore more advanced topics like tf2 transforms, navigation, and perception for humanoid robots.

## Additional Resources

- [ROS2 Documentation](https://docs.ros.org/en/humble/)
- [rclpy API Reference](https://docs.ros2.org/latest/api/rclpy/)
- [URDF Tutorials](http://wiki.ros.org/urdf/Tutorials)
- [ROS2 Examples](https://github.com/ros2/examples)
