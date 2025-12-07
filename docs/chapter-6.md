# Chapter 6: NVIDIA Isaac Platform

## Overview

NVIDIA Isaac is a comprehensive platform for developing, testing, and deploying AI-powered robots. It combines photorealistic simulation (Isaac Sim), AI perception tools (Isaac ROS), and manipulation frameworks to accelerate robotics development. Built on NVIDIA Omniverse, Isaac Sim provides physically accurate simulations with real-time ray tracing, while Isaac ROS offers optimized AI models for perception, navigation, and manipulation. In this chapter, you'll learn how to leverage these powerful tools for humanoid robot development in Physical AI applications.

## 6.1 Installing Isaac Sim and Isaac ROS

### System Requirements

**Minimum Hardware:**
- NVIDIA RTX GPU (RTX 2070 or higher recommended)
- 32 GB RAM (64 GB recommended)
- 50 GB available storage
- Ubuntu 20.04 or 22.04

**Software Prerequisites:**
- NVIDIA Driver 525.60.11 or later
- Docker (for Isaac ROS)
- ROS2 Humble or later

### Installing Isaac Sim

**Method 1: Omniverse Launcher (Recommended)**

```bash
# Download Omniverse Launcher
wget https://install.launcher.omniverse.nvidia.com/installers/omniverse-launcher-linux.AppImage

# Make executable
chmod +x omniverse-launcher-linux.AppImage

# Run launcher
./omniverse-launcher-linux.AppImage
```

**Steps in Omniverse Launcher:**
1. Sign in with NVIDIA account
2. Go to "Exchange" tab
3. Search for "Isaac Sim"
4. Click "Install" (latest version: 2023.1.1+)
5. Launch Isaac Sim from "Library" tab

**Method 2: Docker Container**

```bash
# Pull Isaac Sim Docker image
docker pull nvcr.io/nvidia/isaac-sim:2023.1.1

# Run container
docker run --name isaac-sim --entrypoint bash -it --gpus all \
  -e "ACCEPT_EULA=Y" \
  -v ~/docker/isaac-sim/cache/kit:/isaac-sim/kit/cache:rw \
  -v ~/docker/isaac-sim/cache/ov:/root/.cache/ov:rw \
  -v ~/docker/isaac-sim/cache/pip:/root/.cache/pip:rw \
  -v ~/docker/isaac-sim/cache/glcache:/root/.cache/nvidia/GLCache:rw \
  -v ~/docker/isaac-sim/cache/computecache:/root/.nv/ComputeCache:rw \
  -v ~/docker/isaac-sim/logs:/root/.nvidia-omniverse/logs:rw \
  -v ~/docker/isaac-sim/data:/root/.local/share/ov/data:rw \
  -v ~/docker/isaac-sim/documents:/root/Documents:rw \
  nvcr.io/nvidia/isaac-sim:2023.1.1

# Inside container, run Isaac Sim
./runapp.sh
```

**Verify Installation:**

```bash
# Check Isaac Sim Python API
python -c "from omni.isaac.kit import SimulationApp; print('Isaac Sim installed successfully')"
```

### Installing Isaac ROS

**Step 1: Set up Docker for Isaac ROS**

```bash
# Install NVIDIA Container Toolkit
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | \
  sudo tee /etc/apt/sources.list.d/nvidia-docker.list

sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
sudo systemctl restart docker
```

**Step 2: Clone Isaac ROS repositories**

```bash
# Create workspace
mkdir -p ~/workspaces/isaac_ros-dev/src
cd ~/workspaces/isaac_ros-dev/src

# Clone Isaac ROS common
git clone https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_common.git

# Clone specific packages (example: object detection)
git clone https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_object_detection.git
git clone https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_dnn_inference.git
git clone https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_image_pipeline.git
```

**Step 3: Build Isaac ROS Docker image**

```bash
cd ~/workspaces/isaac_ros-dev/src/isaac_ros_common
./scripts/run_dev.sh ~/workspaces/isaac_ros-dev
```

**Step 4: Build packages inside container**

```bash
# Inside Docker container
cd /workspaces/isaac_ros-dev
colcon build --symlink-install

# Source workspace
source install/setup.bash
```

### Workspace Structure

```
~/workspaces/isaac_ros-dev/
├── src/
│   ├── isaac_ros_common/
│   ├── isaac_ros_object_detection/
│   ├── isaac_ros_dnn_inference/
│   ├── isaac_ros_nvblox/        # 3D reconstruction
│   ├── isaac_ros_visual_slam/   # Visual SLAM
│   └── isaac_ros_apriltag/      # AprilTag detection
├── build/
├── install/
└── log/

~/isaac-sim/
├── apps/
├── extscache/
├── kit/
├── python_samples/
└── standalone_examples/
```

## 6.2 Photorealistic Simulation and Synthetic Data Generation

### Creating a Scene in Isaac Sim

**Basic Scene Setup (Python API):**

```python
from omni.isaac.kit import SimulationApp

# Launch Isaac Sim
simulation_app = SimulationApp({"headless": False})

from omni.isaac.core import World
from omni.isaac.core.objects import DynamicCuboid
from omni.isaac.core.prims import XFormPrim
import omni.isaac.core.utils.prims as prim_utils
import numpy as np

# Create world
world = World(stage_units_in_meters=1.0)
world.scene.add_default_ground_plane()

# Add lighting
prim_utils.create_prim(
    "/World/Light",
    "DistantLight",
    attributes={
        "intensity": 3000.0,
        "color": (1.0, 1.0, 1.0)
    }
)

# Add objects
cube = world.scene.add(
    DynamicCuboid(
        prim_path="/World/Cube",
        name="cube",
        position=np.array([0, 0, 1.0]),
        scale=np.array([0.5, 0.5, 0.5]),
        color=np.array([1.0, 0.0, 0.0])
    )
)

# Reset world
world.reset()

# Simulation loop
for i in range(1000):
    world.step(render=True)

simulation_app.close()
```

### Importing Humanoid Robot

```python
from omni.isaac.kit import SimulationApp
simulation_app = SimulationApp({"headless": False})

from omni.isaac.core import World
from omni.isaac.core.utils.stage import add_reference_to_stage
from omni.isaac.core.robots import Robot
from omni.isaac.core.utils.types import ArticulationAction
import numpy as np

# Create world
world = World()
world.scene.add_default_ground_plane()

# Import robot from URDF or USD
robot_usd_path = "omniverse://localhost/NVIDIA/Assets/Isaac/2023.1.1/Isaac/Robots/Humanoid/humanoid.usd"
add_reference_to_stage(usd_path=robot_usd_path, prim_path="/World/Humanoid")

# Create robot object
robot = world.scene.add(
    Robot(
        prim_path="/World/Humanoid",
        name="humanoid_robot"
    )
)

# Reset world
world.reset()

# Control loop
while simulation_app.is_running():
    world.step(render=True)
    
    # Get robot state
    joint_positions = robot.get_joint_positions()
    
    # Set joint targets (example: simple movement)
    target_positions = joint_positions + np.random.randn(len(joint_positions)) * 0.01
    robot.apply_action(
        ArticulationAction(joint_positions=target_positions)
    )

simulation_app.close()
```

### Photorealistic Materials and Lighting

```python
import omni.isaac.core.utils.prims as prim_utils
from pxr import Gf, UsdGeom, UsdShade

def create_pbr_material(stage, material_path, base_color, roughness=0.5, metallic=0.0):
    """Create physically-based rendering material"""
    
    # Create material
    material = UsdShade.Material.Define(stage, material_path)
    shader = UsdShade.Shader.Define(stage, f"{material_path}/Shader")
    
    shader.CreateIdAttr("UsdPreviewSurface")
    shader.CreateInput("diffuseColor", Sdf.ValueTypeNames.Color3f).Set(base_color)
    shader.CreateInput("roughness", Sdf.ValueTypeNames.Float).Set(roughness)
    shader.CreateInput("metallic", Sdf.ValueTypeNames.Float).Set(metallic)
    
    material.CreateSurfaceOutput().ConnectToSource(shader.ConnectableAPI(), "surface")
    
    return material

def setup_photorealistic_lighting(stage):
    """Configure realistic lighting"""
    
    # Sky dome light
    dome_light = prim_utils.create_prim(
        "/World/DomeLight",
        "DomeLight",
        attributes={
            "intensity": 1000.0,
            "texture:file": "omniverse://localhost/NVIDIA/Assets/Skies/Clear/noon_grass_2k.hdr"
        }
    )
    
    # Key light
    key_light = prim_utils.create_prim(
        "/World/KeyLight",
        "RectLight",
        position=(5, 5, 5),
        attributes={
            "intensity": 5000.0,
            "width": 5.0,
            "height": 5.0,
            "color": (1.0, 0.95, 0.9)
        }
    )
    
    # Fill light
    fill_light = prim_utils.create_prim(
        "/World/FillLight",
        "RectLight",
        position=(-5, 3, 5),
        attributes={
            "intensity": 2000.0,
            "width": 3.0,
            "height": 3.0,
            "color": (0.9, 0.95, 1.0)
        }
    )
```

### Synthetic Data Generation

```python
import omni.replicator.core as rep
from omni.isaac.core import World

class SyntheticDataGenerator:
    def __init__(self, output_dir="~/isaac_data"):
        self.output_dir = output_dir
        self.camera = None
        self.writer = None
    
    def setup_camera(self, position=(3, 3, 3), target=(0, 0, 0)):
        """Create camera for data collection"""
        
        self.camera = rep.create.camera(
            position=position,
            look_at=target,
            focus_distance=5.0,
            focal_length=24.0,
            f_stop=1.8
        )
        
        return self.camera
    
    def setup_randomization(self):
        """Configure domain randomization"""
        
        # Randomize lighting
        with rep.trigger.on_frame(num_frames=100):
            rep.randomizer.light(
                position=rep.distribution.uniform((-10, -10, 5), (10, 10, 10)),
                intensity=rep.distribution.uniform(1000, 5000),
                temperature=rep.distribution.uniform(5000, 7000)
            )
        
        # Randomize object poses
        with rep.trigger.on_frame():
            objects = rep.get.prims(path_pattern="/World/Objects/*")
            with objects:
                rep.modify.pose(
                    position=rep.distribution.uniform((-2, -2, 0), (2, 2, 2)),
                    rotation=rep.distribution.uniform((0, 0, 0), (360, 360, 360))
                )
    
    def setup_writer(self):
        """Configure data writer"""
        
        self.writer = rep.WriterRegistry.get("BasicWriter")
        self.writer.initialize(
            output_dir=self.output_dir,
            rgb=True,
            bounding_box_2d_tight=True,
            semantic_segmentation=True,
            instance_segmentation=True,
            distance_to_camera=True,
            normals=True
        )
        
        self.writer.attach([self.camera])
    
    def generate_dataset(self, num_frames=1000):
        """Generate synthetic dataset"""
        
        rep.orchestrator.run()
        
        for i in range(num_frames):
            rep.orchestrator.step()
            print(f"Generated frame {i+1}/{num_frames}")

# Usage
world = World()
data_gen = SyntheticDataGenerator(output_dir="~/isaac_data/humanoid_dataset")
data_gen.setup_camera(position=(2, 2, 2))
data_gen.setup_randomization()
data_gen.setup_writer()
data_gen.generate_dataset(num_frames=1000)
```

## 6.3 AI-Powered Perception Pipelines

### Object Detection with Isaac ROS

**Launch Object Detection Node:**

```yaml
# object_detection.launch.py
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(
            package='isaac_ros_dnn_image_encoder',
            executable='dnn_image_encoder',
            name='dnn_image_encoder',
            parameters=[{
                'network_image_width': 640,
                'network_image_height': 480,
                'image_mean': [0.5, 0.5, 0.5],
                'image_stddev': [0.5, 0.5, 0.5]
            }],
            remappings=[
                ('image', '/camera/image_raw'),
                ('encoded_tensor', 'tensor_pub')
            ]
        ),
        
        Node(
            package='isaac_ros_triton',
            executable='triton_node',
            name='triton_node',
            parameters=[{
                'model_name': 'detectnet',
                'model_repository_paths': ['/tmp/models'],
                'input_tensor_names': ['input_tensor'],
                'input_binding_names': ['input'],
                'output_tensor_names': ['output_cov', 'output_bbox'],
                'output_binding_names': ['output_cov', 'output_bbox']
            }]
        ),
        
        Node(
            package='isaac_ros_detectnet',
            executable='detectnet_decoder',
            name='detectnet_decoder',
            parameters=[{
                'confidence_threshold': 0.35,
                'label_list': ['person', 'chair', 'table', 'bottle', 'cup']
            }],
            remappings=[
                ('detections', '/detections')
            ]
        )
    ])
```

**Python Perception Pipeline:**

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from vision_msgs.msg import Detection2DArray
from cv_bridge import CvBridge
import cv2
import numpy as np

class PerceptionNode(Node):
    def __init__(self):
        super().__init__('perception_node')
        
        self.bridge = CvBridge()
        
        # Subscribe to camera
        self.image_sub = self.create_subscription(
            Image,
            '/camera/image_raw',
            self.image_callback,
            10
        )
        
        # Subscribe to detections
        self.detection_sub = self.create_subscription(
            Detection2DArray,
            '/detections',
            self.detection_callback,
            10
        )
        
        # Store latest data
        self.latest_image = None
        self.latest_detections = None
        
        self.get_logger().info('Perception node started')
    
    def image_callback(self, msg):
        """Process incoming images"""
        self.latest_image = self.bridge.imgmsg_to_cv2(msg, 'bgr8')
    
    def detection_callback(self, msg):
        """Process detection results"""
        self.latest_detections = msg.detections
        
        if self.latest_image is not None:
            self.visualize_detections()
    
    def visualize_detections(self):
        """Draw bounding boxes on image"""
        if self.latest_detections is None:
            return
        
        image = self.latest_image.copy()
        
        for detection in self.latest_detections:
            # Get bounding box
            bbox = detection.bbox
            center_x = int(bbox.center.position.x)
            center_y = int(bbox.center.position.y)
            width = int(bbox.size_x)
            height = int(bbox.size_y)
            
            # Calculate corners
            x1 = center_x - width // 2
            y1 = center_y - height // 2
            x2 = center_x + width // 2
            y2 = center_y + height // 2
            
            # Get label and confidence
            label = detection.results[0].hypothesis.class_id
            score = detection.results[0].hypothesis.score
            
            # Draw box and label
            cv2.rectangle(image, (x1, y1), (x2, y2), (0, 255, 0), 2)
            text = f'{label}: {score:.2f}'
            cv2.putText(image, text, (x1, y1-10), 
                       cv2.FONT_HERSHEY_SIMPLEX, 0.5, (0, 255, 0), 2)
        
        # Display
        cv2.imshow('Detections', image)
        cv2.waitKey(1)

def main(args=None):
    rclpy.init(args=args)
    node = PerceptionNode()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

### Visual SLAM with Isaac ROS

```python
# visual_slam.launch.py
from launch import LaunchDescription
from launch_ros.actions import Node, ComposableNodeContainer
from launch_ros.descriptions import ComposableNode

def generate_launch_description():
    
    visual_slam_node = ComposableNode(
        name='visual_slam_node',
        package='isaac_ros_visual_slam',
        plugin='nvidia::isaac_ros::visual_slam::VisualSlamNode',
        parameters=[{
            'enable_rectified_pose': True,
            'denoise_input_images': False,
            'rectified_images': True,
            'enable_debug_mode': False,
            'enable_slam_visualization': True,
            'enable_landmarks_view': True,
            'enable_observations_view': True,
            'map_frame': 'map',
            'odom_frame': 'odom',
            'base_frame': 'base_link',
            'input_left_camera_frame': 'left_camera',
            'input_right_camera_frame': 'right_camera'
        }],
        remappings=[
            ('stereo_camera/left/image', '/left/image_raw'),
            ('stereo_camera/left/camera_info', '/left/camera_info'),
            ('stereo_camera/right/image', '/right/image_raw'),
            ('stereo_camera/right/camera_info', '/right/camera_info'),
            ('visual_slam/tracking/odometry', '/odometry')
        ]
    )
    
    visual_slam_container = ComposableNodeContainer(
        name='visual_slam_container',
        namespace='',
        package='rclcpp_components',
        executable='component_container_mt',
        composable_node_descriptions=[visual_slam_node],
        output='screen'
    )
    
    return LaunchDescription([visual_slam_container])
```

### 3D Reconstruction with Nvblox

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image, CameraInfo
from geometry_msgs.msg import TransformStamped
from nvblox_msgs.srv import FilePath
import numpy as np

class ReconstructionNode(Node):
    def __init__(self):
        super().__init__('reconstruction_node')
        
        # Subscribe to depth camera
        self.depth_sub = self.create_subscription(
            Image,
            '/camera/depth/image_raw',
            self.depth_callback,
            10
        )
        
        # Subscribe to RGB camera
        self.rgb_sub = self.create_subscription(
            Image,
            '/camera/rgb/image_raw',
            self.rgb_callback,
            10
        )
        
        # Service client to save mesh
        self.save_mesh_client = self.create_client(
            FilePath,
            '/nvblox_node/save_ply'
        )
        
        self.get_logger().info('3D Reconstruction node started')
    
    def depth_callback(self, msg):
        """Process depth images"""
        # Nvblox handles this automatically through topics
        pass
    
    def rgb_callback(self, msg):
        """Process RGB images"""
        # Nvblox handles this automatically
        pass
    
    def save_reconstruction(self, filepath):
        """Save reconstructed mesh"""
        request = FilePath.Request()
        request.file_path = filepath
        
        future = self.save_mesh_client.call_async(request)
        rclpy.spin_until_future_complete(self, future)
        
        if future.result().success:
            self.get_logger().info(f'Mesh saved to {filepath}')
        else:
            self.get_logger().error('Failed to save mesh')
```

## 6.4 Reinforcement Learning for Robot Control

### Setting up RL Training in Isaac Sim

```python
from omni.isaac.kit import SimulationApp
simulation_app = SimulationApp({"headless": True})

from omni.isaac.core import World
from omni.isaac.core.utils.types import ArticulationAction
import torch
import numpy as np

class HumanoidRLEnv:
    def __init__(self):
        self.world = World()
        self.world.scene.add_default_ground_plane()
        
        # Load robot
        from omni.isaac.core.robots import Robot
        self.robot = self.world.scene.add(
            Robot(prim_path="/World/Humanoid", name="humanoid")
        )
        
        # Define observation and action spaces
        self.num_observations = 48  # Joint positions, velocities, orientation
        self.num_actions = 12  # Joint torques
        
        self.world.reset()
    
    def reset(self):
        """Reset environment"""
        self.world.reset()
        
        # Randomize initial state
        initial_positions = np.random.randn(self.num_actions) * 0.1
        self.robot.set_joint_positions(initial_positions)
        
        return self.get_observations()
    
    def get_observations(self):
        """Get current state"""
        joint_positions = self.robot.get_joint_positions()
        joint_velocities = self.robot.get_joint_velocities()
        
        # Get base orientation
        position, orientation = self.robot.get_world_pose()
        
        obs = np.concatenate([
            joint_positions,
            joint_velocities,
            orientation,
            position
        ])
        
        return obs
    
    def step(self, action):
        """Execute action and return next state"""
        # Apply actions (joint torques)
        self.robot.apply_action(
            ArticulationAction(joint_efforts=action)
        )
        
        # Step simulation
        self.world.step(render=False)
        
        # Get new observations
        obs = self.get_observations()
        
        # Calculate reward
        reward = self.calculate_reward()
        
        # Check if episode is done
        done = self.is_done()
        
        return obs, reward, done, {}
    
    def calculate_reward(self):
        """Reward function for walking"""
        position, orientation = self.robot.get_world_pose()
        velocities = self.robot.get_joint_velocities()
        
        # Reward forward progress
        forward_reward = position[0] * 1.0
        
        # Penalty for falling
        height = position[2]
        upright_reward = height if height > 0.5 else -10.0
        
        # Penalty for high energy consumption
        energy_penalty = -0.001 * np.sum(np.square(velocities))
        
        total_reward = forward_reward + upright_reward + energy_penalty
        
        return total_reward
    
    def is_done(self):
        """Check termination conditions"""
        position, orientation = self.robot.get_world_pose()
        
        # Episode ends if robot falls
        if position[2] < 0.3:
            return True
        
        # Episode ends if robot goes too far
        if abs(position[0]) > 10.0 or abs(position[1]) > 10.0:
            return True
        
        return False

# Training loop with PPO (using stable-baselines3)
from stable_baselines3 import PPO
from stable_baselines3.common.vec_env import DummyVecEnv

def train_walking_policy():
    # Create environment
    env = HumanoidRLEnv()
    vec_env = DummyVecEnv([lambda: env])
    
    # Create PPO agent
    model = PPO(
        "MlpPolicy",
        vec_env,
        learning_rate=3e-4,
        n_steps=2048,
        batch_size=64,
        n_epochs=10,
        gamma=0.99,
        gae_lambda=0.95,
        clip_range=0.2,
        verbose=1,
        tensorboard_log="./humanoid_walking_tensorboard/"
    )
    
    # Train
    model.learn(total_timesteps=1000000)
    
    # Save model
    model.save("humanoid_walking_policy")
    
    return model

# Load and test policy
def test_policy(model_path="humanoid_walking_policy"):
    env = HumanoidRLEnv()
    model = PPO.load(model_path)
    
    obs = env.reset()
    for i in range(1000):
        action, _states = model.predict(obs, deterministic=True)
        obs, reward, done, info = env.step(action)
        
        if done:
            obs = env.reset()

simulation_app.close()
```

### Integration with Isaac Gym

```python
from isaacgym import gymapi
from isaacgym import gymtorch
import torch

class IsaacGymHumanoidEnv:
    def __init__(self, num_envs=4096):
        self.gym = gymapi.acquire_gym()
        self.num_envs = num_envs
        
        # Create sim
        self.sim_params = gymapi.SimParams()
        self.sim_params.dt = 1.0 / 60.0
        self.sim_params.substeps = 2
        self.sim_params.up_axis = gymapi.UP_AXIS_Z
        self.sim_params.gravity = gymapi.Vec3(0.0, 0.0, -9.81)
        
        self.sim = self.gym.create_sim(
            0, 0, gymapi.SIM_PHYSX, self.sim_params
        )
        
        # Load humanoid asset
        asset_root = "assets"
        asset_file = "humanoid.urdf"
        
        asset_options = gymapi.AssetOptions()
        asset_options.fix_base_link = False
        asset_options.default_dof_drive_mode = gymapi.DOF_MODE_EFFORT
        
        self.humanoid_asset = self.gym.load_asset(
            self.sim, asset_root, asset_file, asset_options
        )
        
        # Create environments
        self.envs = []
        self.humanoid_handles = []
        
        env_lower = gymapi.Vec3(-2.0, -2.0, 0.0)
        env_upper = gymapi.Vec3(2.0, 2.0, 2.0)
        
        num_per_row = int(np.sqrt(self.num_envs))
        spacing = 2.0
        
        for i in range(self.num_envs):
            # Create env
            env = self.gym.create_env(
                self.sim, env_lower, env_upper, num_per_row
            )
            self.envs.append(env)
            
            # Add humanoid
            pose = gymapi.Transform()
            pose.p = gymapi.Vec3(0.0, 0.0, 1.0)
            
            humanoid_handle = self.gym.create_actor(
                env, self.humanoid_asset, pose, "humanoid", i, 1
            )
            self.humanoid_handles.append(humanoid_handle)
        
        # Prepare simulation
        self.gym.prepare_sim(self.sim)
        
        # Get GPU tensors
        self.root_states = self.gym.acquire_actor_root_state_tensor(self.sim)
        self.dof_states = self.gym.acquire_dof_state_tensor(self.sim)
        
        self.root_states_tensor = gymtorch.wrap_tensor(self.root_states)
        self.dof_states_tensor = gymtorch.wrap_tensor(self.dof_states)
    
    def reset(self):
        """Reset all environments"""
        # Reset DOF states
        initial_dof_states = torch.zeros_like(self.dof_states_tensor)
        self.gym.set_dof_state_tensor(self.sim, gymtorch.unwrap_tensor(initial_dof_states))
        
        # Reset root states
        initial_root_states = self.root_states_tensor.clone()
        initial_root_states[:, 2] = 1.0  # Set height
        self.gym.set_actor_root_state_tensor(self.sim, gymtorch.unwrap_tensor(initial_root_states))
    
    def step(self, actions):
        """Step all environments in parallel"""
        # Apply actions
        self.gym.set_dof_actuation_force_tensor(
            self.sim, gymtorch.unwrap_tensor(actions)
        )
        
        # Step simulation
        self.gym.simulate(self.sim)
        self.gym.fetch_results(self.sim, True)
        
        # Refresh tensors
        self.gym.refresh_actor_root_state_tensor(self.sim)
        self.gym.refresh_dof_state_tensor(self.sim)
        
        # Calculate observations and rewards
        obs = self.get_observations()
        rewards = self.calculate_rewards()
        dones = self.check_termination()
        
        return obs, rewards, dones
    
    def get_observations(self):
        """Get observations for all environments"""
        # Extract relevant state information
        root_positions = self.root_states_tensor[:, 0:3]
        root_orientations = self.root_states_tensor[:, 3:7]
        root_velocities = self.root_states_tensor[:, 7:10]
        root_ang_velocities = self.root_states_tensor[:, 10:13]
        
        dof_positions = self.dof_states_tensor[:, 0]
        dof_velocities = self.dof_states_tensor[:, 1]
        
        # Concatenate observations
        obs = torch.cat([
            root_positions,
            root_orientations,
            root_velocities,
            root_ang_velocities,
            dof_positions,
            dof_velocities
        ], dim=-1)
        
        return obs
    
    def calculate_rewards(self):
        """Calculate rewards for all environments"""
        # Forward velocity reward
        forward_vel = self.root_states_tensor[:, 7]
        forward_reward = forward_vel
        
        # Height reward (stay upright)
        height = self.root_states_tensor[:, 2]
        height_reward = torch.where(height > 0.8, torch.ones_like(height), -torch.ones_like(height))
        
        # Energy penalty
        dof_velocities = self.dof_states_tensor[:, 1]
        energy_penalty = -0.01 * torch.sum(dof_velocities ** 2, dim=-1)
        
        total_reward = forward_reward + height_reward + energy_penalty
        
        return total_reward
    
    def check_termination(self):
        """Check which environments should be reset"""
        height = self.root_states_tensor[:, 2]
        
        # Terminate if fallen
        dones = height < 0.5
        
        return dones
```

## Exercises

### Exercise 1: Robot Navigation in Isaac Sim

**Objective:** Simulate a humanoid robot navigating through an obstacle course using Isaac Sim's navigation stack.

**Requirements:**
1. Create a scene with obstacles and waypoints
2. Configure navigation parameters
3. Implement goal-based navigation
4. Visualize path planning
5. Handle dynamic obstacles

**Step-by-step implementation:**

```python
from omni.isaac.kit import SimulationApp
simulation_app = SimulationApp({"headless": False})

from omni.isaac.core import World
from omni.isaac.core.utils.stage import add_reference_to_stage
from omni.isaac.wheeled_robots.controllers.differential_controller import DifferentialController
from omni.isaac.wheeled_robots.robots import WheeledRobot
import omni.isaac.core.utils.prims as prim_utils
from omni.isaac.core.prims import XFormPrim
import numpy as np

class NavigationExercise:
    def __init__(self):
        # Create world
        self.world = World()
        self.world.scene.add_default_ground_plane()
        
        # Setup scene
        self.setup_environment()
        self.setup_robot()
        self.setup_navigation()
        
        self.world.reset()
    
    def setup_environment(self):
        """Create obstacle course"""
        
        # TODO: Create walls
        self.create_obstacle("Wall1", position=(2, 0, 0.5), scale=(0.1, 3, 1))
        self.create_obstacle("Wall2", position=(-2, 0, 0.5), scale=(0.1, 3, 1))
        
        # TODO: Create obstacles
        self.create_obstacle("Box1", position=(1, 1, 0.25), scale=(0.5, 0.5, 0.5))
        self.create_obstacle("Box2", position=(-1, -1, 0.25), scale=(0.5, 0.5, 0.5))
        self.create_obstacle("Cylinder1", position=(0, 2, 0.5), scale=(0.3, 0.3, 1), shape="Cylinder")
        
        # TODO: Create goal markers
        self.create_goal_marker("Goal", position=(3, 3, 0.1))
    
    def create_obstacle(self, name, position, scale, shape="Cube"):
        """Helper to create obstacles"""
        prim_path = f"/World/Obstacles/{name}"
        
        if shape == "Cube":
            prim = prim_utils.create_prim(
                prim_path,
                "Cube",
                position=position,
                scale=scale
            )
        elif shape == "Cylinder":
            prim = prim_utils.create_prim(
                prim_path,
                "Cylinder",
                position=position,
                scale=scale
            )
        
        # Add collision
        from pxr import UsdPhysics
        UsdPhysics.CollisionAPI.Apply(prim)
        
        return prim
    
    def create_goal_marker(self, name, position):
        """Create visual goal marker"""
        prim_utils.create_prim(
            f"/World/Goals/{name}",
            "Sphere",
            position=position,
            scale=(0.2, 0.2, 0.2),
            attributes={"primvars:displayColor": [(0, 1, 0)]}
        )
    
    def setup_robot(self):
        """Load and configure robot"""
        # TODO: Load humanoid or mobile robot
        robot_usd = "omniverse://localhost/NVIDIA/Assets/Isaac/2023.1.1/Isaac/Robots/Carter/nova_carter.usd"
        add_reference_to_stage(usd_path=robot_usd, prim_path="/World/Robot")
        
        self.robot = self.world.scene.add(
            WheeledRobot(
                prim_path="/World/Robot",
                name="navigation_robot",
                wheel_dof_names=["joint_wheel_left", "joint_wheel_right"],
                create_robot=True
            )
        )
    
    def setup_navigation(self):
        """Configure navigation stack"""
        # TODO: Set up navigation parameters
        self.goal_position = np.array([3.0, 3.0, 0.0])
        self.path_waypoints = []
        
        # Simple path planning
        self.plan_path()
    
    def plan_path(self):
        """Simple A* path planning"""
        # TODO: Implement path planning algorithm
        # For this exercise, use simple waypoint following
        
        current_pos = np.array([0.0, 0.0, 0.0])
        
        # Create waypoints
        self.path_waypoints = [
            np.array([1.0, 0.5, 0.0]),
            np.array([2.0, 1.5, 0.0]),
            np.array([2.5, 2.5, 0.0]),
            self.goal_position
        ]
        
        print(f"Path planned with {len(self.path_waypoints)} waypoints")
    
    def navigate_to_goal(self):
        """Execute navigation"""
        current_waypoint_idx = 0
        
        while simulation_app.is_running():
            self.world.step(render=True)
            
            if current_waypoint_idx >= len(self.path_waypoints):
                print("Goal reached!")
                break
            
            # Get current position
            position, _ = self.robot.get_world_pose()
            current_pos = position[:2]  # x, y only
            
            # Get target waypoint
            target = self.path_waypoints[current_waypoint_idx][:2]
            
            # Calculate direction and distance
            direction = target - current_pos
            distance = np.linalg.norm(direction)
            
            # TODO: Implement control logic
            if distance < 0.5:  # Reached waypoint
                current_waypoint_idx += 1
                print(f"Reached waypoint {current_waypoint_idx}")
                continue
            
            # TODO: Apply control commands to move toward waypoint
            # Use differential drive or articulation control

# Run exercise
exercise = NavigationExercise()
exercise.navigate_to_goal()

simulation_app.close()
```

**Tasks to complete:**
- [ ] Create an obstacle course with at least 5 obstacles
- [ ] Implement path planning (A* or RRT)
- [ ] Add collision avoidance
- [ ] Visualize planned path vs executed path
- [ ] Handle dynamic obstacles
- [ ] Measure navigation success rate

**Expected output:**
- Robot successfully navigates to goal
- Avoids all obstacles
- Follows planned path within tolerance
- Completes navigation in under 60 seconds

### Exercise 2: Train AI Perception Model for Object Detection

**Objective:** Generate synthetic training data and train a custom object detection model to identify objects in the environment.

**Requirements:**
1. Generate synthetic dataset with domain randomization
2. Prepare data in COCO format
3. Train detection model (YOLO or Detectnet)
4. Deploy model in Isaac ROS
5. Evaluate performance

**Part 1: Data Generation**

```python
from omni.isaac.kit import SimulationApp
simulation_app = SimulationApp({"headless": False})

import omni.replicator.core as rep
from omni.isaac.core import World
import omni.isaac.core.utils.prims as prim_utils
import json
import os

class SyntheticDatasetGenerator:
    def __init__(self, output_dir="~/isaac_perception_data"):
        self.output_dir = os.path.expanduser(output_dir)
        os.makedirs(self.output_dir, exist_ok=True)
        
        self.world = World()
        self.world.scene.add_default_ground_plane()
        
        self.camera = None
        self.objects = []
        
    def create_scene(self):
        """Create scene with objects to detect"""
        
        # Define object classes
        object_classes = [
            {"name": "cube", "shape": "Cube", "color": (1, 0, 0)},
            {"name": "sphere", "shape": "Sphere", "color": (0, 1, 0)},
            {"name": "cylinder", "shape": "Cylinder", "color": (0, 0, 1)},
            {"name": "cone", "shape": "Cone", "color": (1, 1, 0)}
        ]
        
        # TODO: Create multiple instances of each object
        for i, obj_class in enumerate(object_classes):
            for j in range(3):  # 3 instances per class
                obj_name = f"{obj_class['name']}_{j}"
                
                prim = prim_utils.create_prim(
                    f"/World/Objects/{obj_name}",
                    obj_class['shape'],
                    position=(0, 0, 0.5),
                    scale=(0.3, 0.3, 0.3),
                    attributes={
                        "primvars:displayColor": [obj_class['color']]
                    }
                )
                
                # Add semantic label
                from pxr import Semantics
                sem = Semantics.SemanticsAPI.Apply(prim, "class")
                sem.CreateSemanticTypeAttr().Set(obj_class['name'])
                sem.CreateSemanticDataAttr().Set(obj_class['name'])
                
                self.objects.append({
                    "prim_path": f"/World/Objects/{obj_name}",
                    "class": obj_class['name'],
                    "class_id": i
                })
    
    def setup_camera(self):
        """Create camera for capturing data"""
        
        self.camera = rep.create.camera(
            position=(3, 3, 2),
            look_at=(0, 0, 0),
            focus_distance=5.0,
            focal_length=24.0,
            f_stop=1.8
        )
        
        # Attach render products
        render_product = rep.create.render_product(self.camera, (640, 480))
        
        return render_product
    
    def setup_randomization(self):
        """Configure domain randomization"""
        
        # TODO: Randomize object poses
        with rep.trigger.on_frame(num_frames=1):
            objects_prims = rep.get.prims(path_pattern="/World/Objects/*")
            
            with objects_prims:
                rep.modify.pose(
                    position=rep.distribution.uniform((-2, -2, 0.5), (2, 2, 1.5)),
                    rotation=rep.distribution.uniform((0, 0, 0), (360, 360, 360)),
                    scale=rep.distribution.uniform(0.2, 0.5)
                )
        
        # TODO: Randomize lighting
        with rep.trigger.on_frame(num_frames=1):
            rep.randomizer.light(
                position=rep.distribution.uniform((-5, -5, 3), (5, 5, 8)),
                intensity=rep.distribution.uniform(1000, 8000),
                temperature=rep.distribution.uniform(4000, 8000),
                color=rep.distribution.uniform((0.8, 0.8, 0.8), (1, 1, 1))
            )
        
        # TODO: Randomize camera viewpoint
        with rep.trigger.on_frame(num_frames=1):
            with self.camera:
                rep.modify.pose(
                    position=rep.distribution.uniform((1, 1, 1), (4, 4, 3)),
                    look_at=(0, 0, 0.5)
                )
    
    def setup_writer(self, render_product):
        """Configure data writer for COCO format"""
        
        # Use BasicWriter with annotations
        writer = rep.WriterRegistry.get("BasicWriter")
        
        writer.initialize(
            output_dir=self.output_dir,
            rgb=True,
            bounding_box_2d_tight=True,
            semantic_segmentation=True,
            instance_segmentation=True,
            bounding_box_3d=False,
            distance_to_image_plane=True
        )
        
        writer.attach([render_product])
        
        return writer
    
    def generate_dataset(self, num_frames=1000):
        """Generate synthetic dataset"""
        
        print(f"Generating {num_frames} frames...")
        
        # Create scene
        self.create_scene()
        
        # Setup camera
        render_product = self.setup_camera()
        
        # Setup randomization
        self.setup_randomization()
        
        # Setup writer
        writer = self.setup_writer(render_product)
        
        # Reset world
        self.world.reset()
        
        # Run replicator
        rep.orchestrator.run()
        
        # Generate frames
        for i in range(num_frames):
            rep.orchestrator.step()
            
            if i % 100 == 0:
                print(f"Generated {i}/{num_frames} frames")
        
        print(f"Dataset generation complete! Saved to {self.output_dir}")
        
        # Convert to COCO format
        self.convert_to_coco()
    
    def convert_to_coco(self):
        """Convert BasicWriter output to COCO format"""
        
        # TODO: Parse BasicWriter JSON outputs
        # TODO: Create COCO format annotations
        
        coco_data = {
            "images": [],
            "annotations": [],
            "categories": [
                {"id": 0, "name": "cube"},
                {"id": 1, "name": "sphere"},
                {"id": 2, "name": "cylinder"},
                {"id": 3, "name": "cone"}
            ]
        }
        
        # Save COCO annotations
        output_path = os.path.join(self.output_dir, "annotations.json")
        with open(output_path, 'w') as f:
            json.dump(coco_data, f, indent=2)
        
        print(f"COCO annotations saved to {output_path}")

# Run data generation
generator = SyntheticDatasetGenerator(output_dir="~/isaac_perception_data")
generator.generate_dataset(num_frames=1000)

simulation_app.close()
```

**Part 2: Model Training**

```python
# train_detector.py
import torch
from torch.utils.data import Dataset, DataLoader
from torchvision.models.detection import fasterrcnn_resnet50_fpn
from torchvision.transforms import functional as F
import json
import os
from PIL import Image
import numpy as np

class SyntheticDataset(Dataset):
    def __init__(self, root_dir, annotations_file):
        self.root_dir = root_dir
        
        # Load COCO annotations
        with open(annotations_file, 'r') as f:
            self.coco = json.load(f)
        
        self.images = self.coco['images']
        self.annotations = self.coco['annotations']
        
    def __len__(self):
        return len(self.images)
    
    def __getitem__(self, idx):
        # Load image
        img_info = self.images[idx]
        img_path = os.path.join(self.root_dir, img_info['file_name'])
        image = Image.open(img_path).convert('RGB')
        
        # Get annotations for this image
        img_id = img_info['id']
        anns = [ann for ann in self.annotations if ann['image_id'] == img_id]
        
        # Extract boxes and labels
        boxes = []
        labels = []
        
        for ann in anns:
            x, y, w, h = ann['bbox']
            boxes.append([x, y, x + w, y + h])
            labels.append(ann['category_id'])
        
        # Convert to tensors
        boxes = torch.as_tensor(boxes, dtype=torch.float32)
        labels = torch.as_tensor(labels, dtype=torch.int64)
        
        # Convert image to tensor
        image = F.to_tensor(image)
        
        target = {
            'boxes': boxes,
            'labels': labels,
            'image_id': torch.tensor([img_id])
        }
        
        return image, target

def train_model(data_dir, epochs=10, batch_size=4):
    """Train object detection model"""
    
    # TODO: Load dataset
    dataset = SyntheticDataset(
        root_dir=data_dir,
        annotations_file=os.path.join(data_dir, 'annotations.json')
    )
    
    # Split into train/val
    train_size = int(0.8 * len(dataset))
    val_size = len(dataset) - train_size
    train_dataset, val_dataset = torch.utils.data.random_split(
        dataset, [train_size, val_size]
    )
    
    # Create data loaders
    train_loader = DataLoader(
        train_dataset,
        batch_size=batch_size,
        shuffle=True,
        collate_fn=lambda x: tuple(zip(*x))
    )
    
    val_loader = DataLoader(
        val_dataset,
        batch_size=batch_size,
        shuffle=False,
        collate_fn=lambda x: tuple(zip(*x))
    )
    
    # TODO: Create model
    num_classes = 5  # 4 object classes + background
    model = fasterrcnn_resnet50_fpn(pretrained=True)
    
    # Replace classifier
    in_features = model.roi_heads.box_predictor.cls_score.in_features
    model.roi_heads.box_predictor = FastRCNNPredictor(in_features, num_classes)
    
    # Move to GPU
    device = torch.device('cuda') if torch.cuda.is_available() else torch.device('cpu')
    model.to(device)
    
    # TODO: Setup optimizer
    optimizer = torch.optim.SGD(
        model.parameters(),
        lr=0.005,
        momentum=0.9,
        weight_decay=0.0005
    )
    
    lr_scheduler = torch.optim.lr_scheduler.StepLR(
        optimizer,
        step_size=3,
        gamma=0.1
    )
    
    # TODO: Training loop
    for epoch in range(epochs):
        model.train()
        epoch_loss = 0
        
        for images, targets in train_loader:
            images = list(img.to(device) for img in images)
            targets = [{k: v.to(device) for k, v in t.items()} for t in targets]
            
            loss_dict = model(images, targets)
            losses = sum(loss for loss in loss_dict.values())
            
            optimizer.zero_grad()
            losses.backward()
            optimizer.step()
            
            epoch_loss += losses.item()
        
        lr_scheduler.step()
        
        print(f"Epoch {epoch+1}/{epochs}, Loss: {epoch_loss/len(train_loader):.4f}")
    
    # Save model
    torch.save(model.state_dict(), 'object_detector.pth')
    print("Model saved to object_detector.pth")
    
    return model

# Run training
if __name__ == '__main__':
    model = train_model(
        data_dir=os.path.expanduser('~/isaac_perception_data'),
        epochs=10,
        batch_size=4
    )
```

**Part 3: Model Deployment**

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from vision_msgs.msg import Detection2DArray, Detection2D, ObjectHypothesisWithPose
from cv_bridge import CvBridge
import torch
import torchvision.transforms as T
import cv2
import numpy as np

class CustomDetectorNode(Node):
    def __init__(self):
        super().__init__('custom_detector_node')
        
        # Load trained model
        self.model = self.load_model('object_detector.pth')
        self.device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
        self.model.to(self.device)
        self.model.eval()
        
        # Class names
        self.class_names = ['background', 'cube', 'sphere', 'cylinder', 'cone']
        
        # ROS setup
        self.bridge = CvBridge()
        
        self.image_sub = self.create_subscription(
            Image,
            '/camera/image_raw',
            self.image_callback,
            10
        )
        
        self.detection_pub = self.create_publisher(
            Detection2DArray,
            '/detections',
            10
        )
        
        self.get_logger().info('Custom detector node started')
    
    def load_model(self, model_path):
        """Load trained model"""
        from torchvision.models.detection import fasterrcnn_resnet50_fpn
        
        model = fasterrcnn_resnet50_fpn(pretrained=False, num_classes=5)
        model.load_state_dict(torch.load(model_path))
        
        return model
    
    def image_callback(self, msg):
        """Process incoming images"""
        # Convert ROS image to CV2
        cv_image = self.bridge.imgmsg_to_cv2(msg, 'rgb8')
        
        # Run inference
        detections = self.detect(cv_image)
        
        # Publish detections
        self.publish_detections(detections, msg.header)
        
        # Visualize (optional)
        self.visualize(cv_image, detections)
    
    def detect(self, image):
        """Run object detection"""
        # Preprocess
        transform = T.Compose([T.ToTensor()])
        image_tensor = transform(image).to(self.device)
        
        # Inference
        with torch.no_grad():
            predictions = self.model([image_tensor])[0]
        
        return predictions
    
    def publish_detections(self, predictions, header):
        """Publish detection results"""
        detection_array = Detection2DArray()
        detection_array.header = header
        
        for i in range(len(predictions['boxes'])):
            score = predictions['scores'][i].item()
            
            if score < 0.5:  # Confidence threshold
                continue
            
            detection = Detection2D()
            
            # Bounding box
            box = predictions['boxes'][i].cpu().numpy()
            detection.bbox.center.position.x = float((box[0] + box[2]) / 2)
            detection.bbox.center.position.y = float((box[1] + box[3]) / 2)
            detection.bbox.size_x = float(box[2] - box[0])
            detection.bbox.size_y = float(box[3] - box[1])
            
            # Class and score
            class_id = predictions['labels'][i].item()
            hypothesis = ObjectHypothesisWithPose()
            hypothesis.hypothesis.class_id = self.class_names[class_id]
            hypothesis.hypothesis.score = score
            
            detection.results.append(hypothesis)
            detection_array.detections.append(detection)
        
        self.detection_pub.publish(detection_array)
    
    def visualize(self, image, predictions):
        """Visualize detections"""
        vis_image = image.copy()
        
        for i in range(len(predictions['boxes'])):
            score = predictions['scores'][i].item()
            
            if score < 0.5:
                continue
            
            box = predictions['boxes'][i].cpu().numpy().astype(int)
            class_id = predictions['labels'][i].item()
            
            # Draw box
            cv2.rectangle(vis_image, (box[0], box[1]), (box[2], box[3]), (0, 255, 0), 2)
            
            # Draw label
            label = f'{self.class_names[class_id]}: {score:.2f}'
            cv2.putText(vis_image, label, (box[0], box[1]-10),
                       cv2.FONT_HERSHEY_SIMPLEX, 0.5, (0, 255, 0), 2)
        
        cv2.imshow('Detections', cv2.cvtColor(vis_image, cv2.COLOR_RGB2BGR))
        cv2.waitKey(1)

def main(args=None):
    rclpy.init(args=args)
    node = CustomDetectorNode()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()
```

**Tasks to complete:**
- [ ] Generate 1000+ training images
- [ ] Implement domain randomization
- [ ] Convert data to COCO format
- [ ] Train detection model (10+ epochs)
- [ ] Achieve >80% mAP on validation set
- [ ] Deploy model in Isaac ROS
- [ ] Test real-time performance

**Evaluation metrics:**
- Mean Average Precision (mAP)
- Inference time (fps)
- Detection accuracy per class
- False positive rate

## Summary

In this chapter, you learned:
- Installing and configuring NVIDIA Isaac Sim and Isaac ROS
- Creating photorealistic simulations with ray tracing
- Generating synthetic training data with domain randomization
- Building AI perception pipelines with optimized models
- Training reinforcement learning policies for robot control
- Deploying trained models in production systems

**Key advantages of Isaac Platform:**
- GPU-accelerated simulation for fast iteration
- Physically accurate environments
- Integrated AI tools and pre-trained models
- Scalable training with Isaac Gym
- Production-ready deployment with Isaac ROS

## Additional Resources

- [Isaac Sim Documentation](https://docs.omniverse.nvidia.com/isaacsim/latest/index.html)
- [Isaac ROS Documentation](https://nvidia-isaac-ros.github.io/)
- [Isaac Gym Paper](https://arxiv.org/abs/2108.10470)
- [Replicator Tutorials](https://docs.omniverse.nvidia.com/extensions/latest/ext_replicator.html)
- [Isaac ROS GitHub](https://github.com/NVIDIA-ISAAC-ROS)
-