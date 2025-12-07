# Chapter 5: Digital Twin

## Overview

A Digital Twin is a virtual replica of a physical robot that mirrors its state, behavior, and environment in real-time. Unlike traditional simulation, which focuses on testing and validation, a Digital Twin maintains a continuous bidirectional connection with the physical system. In this chapter, you'll learn how to create high-fidelity Digital Twins using Unity, enabling advanced visualization, monitoring, and predictive analytics for humanoid robots in Physical AI applications.

## 5.1 Digital Twin Definition and Importance

### What is a Digital Twin?

A **Digital Twin** is a dynamic, virtual representation of a physical robot that:
- **Mirrors real-time state**: Reflects the actual robot's position, orientation, and sensor readings
- **Enables bidirectional communication**: Sends commands to and receives data from the physical robot
- **Provides high-fidelity visualization**: Offers photorealistic rendering for better understanding
- **Supports analytics**: Enables monitoring, diagnostics, and predictive maintenance
- **Facilitates remote operation**: Allows operators to control robots from anywhere

### Digital Twin vs Traditional Simulation

| Aspect | Traditional Simulation | Digital Twin |
|--------|----------------------|--------------|
| **Connection** | Isolated, offline | Connected to real robot |
| **Data Flow** | One-way (simulation → analysis) | Bidirectional (robot ↔ twin) |
| **Purpose** | Testing, validation | Monitoring, control, prediction |
| **Timing** | Pre-deployment | Continuous operation |
| **Fidelity** | May use simplified models | High-fidelity, real-time sync |
| **Updates** | Static during test | Dynamic, updates with robot |

### Why Digital Twins Matter for Physical AI

**1. Remote Monitoring and Control**
- Operators can visualize robot state from anywhere
- Critical for robots in hazardous or remote environments
- Enables multi-robot fleet management

**2. Predictive Maintenance**
- Analyze sensor data to predict failures
- Schedule maintenance before breakdowns occur
- Reduce downtime and operational costs

**3. Training and Simulation**
- Test new behaviors safely in virtual environment
- Train operators without risk to hardware
- Validate algorithms before deployment

**4. Performance Optimization**
- Analyze real-world performance data
- Identify inefficiencies and bottlenecks
- A/B test different control strategies

**5. Human-Robot Collaboration**
- Improve transparency of robot intentions
- Enable intuitive interfaces for non-experts
- Enhance safety through visualization

### Digital Twin Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Cloud Platform                        │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │  Analytics  │  │  Data Store  │  │  ML Pipeline  │  │
│  └─────────────┘  └──────────────┘  └───────────────┘  │
└────────────┬────────────────────────────────┬───────────┘
             │                                │
             ↓                                ↓
    ┌────────────────┐              ┌────────────────┐
    │ Physical Robot │◄────────────►│ Digital Twin   │
    │                │  ROS2/MQTT   │  (Unity)       │
    │ - Sensors      │              │ - Visualization│
    │ - Actuators    │              │ - UI/Controls  │
    │ - Controllers  │              │ - Simulation   │
    └────────────────┘              └────────────────┘
```

## 5.2 Setting Up Unity for Humanoid Simulation

### Installation and Setup

**Step 1: Install Unity Hub and Unity Editor**

Download Unity Hub from [unity.com](https://unity.com/download)

```bash
# For Linux
wget https://public-cdn.cloud.unity3d.com/hub/prod/UnityHub.AppImage
chmod +x UnityHub.AppImage
./UnityHub.AppImage

# Install Unity Editor 2022.3 LTS (recommended for robotics)
# Through Unity Hub: Installs → Add → 2022.3 LTS
# Include modules: Linux Build Support, Windows Build Support
```

**Step 2: Install Required Packages**

Within Unity, install these packages via Window → Package Manager:

- **Unity Robotics Hub** (for ROS2 integration)
- **Universal Render Pipeline (URP)** (for better graphics)
- **ML-Agents** (for AI/RL integration)
- **ProBuilder** (for environment creation)
- **Cinemachine** (for camera control)

**Step 3: Create New Project**

```
1. Open Unity Hub
2. Click "New Project"
3. Select "3D (URP)" template
4. Name: "HumanoidDigitalTwin"
5. Click "Create Project"
```

### Project Structure

```
HumanoidDigitalTwin/
├── Assets/
│   ├── Scripts/
│   │   ├── ROS2/
│   │   │   ├── ROS2Connector.cs
│   │   │   ├── JointStateSubscriber.cs
│   │   │   └── SensorPublisher.cs
│   │   ├── Robot/
│   │   │   ├── RobotController.cs
│   │   │   ├── JointController.cs
│   │   │   └── IKController.cs
│   │   └── UI/
│   │       ├── RobotDashboard.cs
│   │       └── TelemetryDisplay.cs
│   ├── Models/
│   │   ├── Humanoid/
│   │   │   ├── humanoid.fbx
│   │   │   └── humanoid_materials/
│   │   └── Environment/
│   ├── Scenes/
│   │   ├── MainScene.unity
│   │   └── TestRoom.unity
│   ├── Materials/
│   ├── Prefabs/
│   └── Resources/
├── Packages/
└── ProjectSettings/
```

### Installing ROS2 Unity Integration

**Unity Robotics Hub Setup:**

```bash
# In your ROS2 workspace
cd ~/ros2_ws/src

# Clone Unity Robotics Hub
git clone https://github.com/Unity-Technologies/ROS-TCP-Endpoint.git

# Build
cd ~/ros2_ws
colcon build --packages-select ros_tcp_endpoint

# Source
source install/setup.bash
```

**In Unity (Package Manager):**

1. Window → Package Manager
2. Click "+" → "Add package from git URL"
3. Enter: `https://github.com/Unity-Technologies/Unity-Robotics-Hub.git?path=/com.unity.robotics.ros-tcp-connector`
4. Import the package

### Basic Unity Scene Setup

Create a new script `ROS2Connector.cs`:

```csharp
using UnityEngine;
using Unity.Robotics.ROSTCPConnector;
using RosMessageTypes.Sensor;
using RosMessageTypes.Geometry;

public class ROS2Connector : MonoBehaviour
{
    private ROSConnection ros;
    
    [Header("ROS2 Configuration")]
    public string rosIPAddress = "127.0.0.1";
    public int rosPort = 10000;
    
    [Header("Topics")]
    public string jointStateTopic = "/humanoid/joint_states";
    public string imuTopic = "/humanoid/imu/data";
    public string cmdVelTopic = "/humanoid/cmd_vel";
    
    void Start()
    {
        // Initialize ROS connection
        ros = ROSConnection.GetOrCreateInstance();
        ros.ConnectOnStart = true;
        ros.RosIPAddress = rosIPAddress;
        ros.RosPort = rosPort;
        
        // Register subscribers
        ros.Subscribe<JointStateMsg>(jointStateTopic, JointStateCallback);
        ros.Subscribe<TwistMsg>(cmdVelTopic, CmdVelCallback);
        
        // Register publishers
        ros.RegisterPublisher<ImuMsg>(imuTopic);
        
        Debug.Log("ROS2 Connector initialized");
    }
    
    void JointStateCallback(JointStateMsg jointState)
    {
        // Process incoming joint states
        for (int i = 0; i < jointState.name.Length; i++)
        {
            string jointName = jointState.name[i];
            double position = jointState.position[i];
            
            // Update robot model (we'll implement this next)
            UpdateJoint(jointName, (float)position);
        }
    }
    
    void CmdVelCallback(TwistMsg twist)
    {
        // Process velocity commands
        Vector3 linearVel = new Vector3(
            (float)twist.linear.x,
            (float)twist.linear.y,
            (float)twist.linear.z
        );
        
        Vector3 angularVel = new Vector3(
            (float)twist.angular.x,
            (float)twist.angular.y,
            (float)twist.angular.z
        );
        
        // Apply to robot (implement in robot controller)
    }
    
    void UpdateJoint(string jointName, float angle)
    {
        // Find and update joint in robot model
        GameObject joint = GameObject.Find(jointName);
        if (joint != null)
        {
            joint.transform.localRotation = 
                Quaternion.Euler(0, 0, angle * Mathf.Rad2Deg);
        }
    }
    
    public void PublishIMUData(Vector3 linearAccel, Vector3 angularVel, Quaternion orientation)
    {
        ImuMsg imuMsg = new ImuMsg
        {
            header = new RosMessageTypes.Std.HeaderMsg
            {
                stamp = new RosMessageTypes.BuiltinInterfaces.TimeMsg
                {
                    sec = (int)Time.time,
                    nanosec = (uint)((Time.time % 1) * 1e9)
                },
                frame_id = "imu_link"
            },
            orientation = new QuaternionMsg
            {
                x = orientation.x,
                y = orientation.y,
                z = orientation.z,
                w = orientation.w
            },
            angular_velocity = new Vector3Msg
            {
                x = angularVel.x,
                y = angularVel.y,
                z = angularVel.z
            },
            linear_acceleration = new Vector3Msg
            {
                x = linearAccel.x,
                y = linearAccel.y,
                z = linearAccel.z
            }
        };
        
        ros.Publish(imuTopic, imuMsg);
    }
}
```

### Importing Robot Models

**Option 1: From URDF**

Unity has URDF importers that can convert ROS2 robot descriptions:

```csharp
using UnityEngine;
using Unity.Robotics.UrdfImporter;

public class URDFImporter : MonoBehaviour
{
    public string urdfPath = "Assets/Models/Humanoid/robot.urdf";
    
    void Start()
    {
        // Import URDF
        GameObject robot = UrdfRobotExtensions.Create(urdfPath);
        
        // Configure imported robot
        robot.transform.position = Vector3.zero;
        robot.transform.rotation = Quaternion.identity;
        
        // Add physics components
        AddPhysicsComponents(robot);
    }
    
    void AddPhysicsComponents(GameObject robot)
    {
        // Add ArticulationBody components for realistic physics
        foreach (Transform child in robot.GetComponentsInChildren<Transform>())
        {
            if (child.GetComponent<Rigidbody>() != null)
            {
                Destroy(child.GetComponent<Rigidbody>());
                child.gameObject.AddComponent<ArticulationBody>();
            }
        }
    }
}
```

**Option 2: Manual Model Creation**

1. Import FBX/OBJ model: Assets → Import New Asset
2. Drag model into scene
3. Add ArticulationBody components for joints
4. Configure joint properties

### Creating a Humanoid Robot Prefab

```csharp
using UnityEngine;

public class HumanoidRobotSetup : MonoBehaviour
{
    void SetupHumanoid()
    {
        // Create root
        GameObject robot = new GameObject("HumanoidRobot");
        ArticulationBody rootBody = robot.AddComponent<ArticulationBody>();
        rootBody.immovable = false;
        rootBody.useGravity = true;
        
        // Create torso
        GameObject torso = CreateLink("Torso", robot.transform, 
                                      new Vector3(0.3f, 0.5f, 0.2f));
        
        // Create right leg
        GameObject rightHip = CreateJoint("RightHip", torso.transform, 
                                         new Vector3(0.1f, -0.25f, 0),
                                         ArticulationJointType.SphericalJoint);
        
        GameObject rightThigh = CreateLink("RightThigh", rightHip.transform,
                                          new Vector3(0.1f, 0.4f, 0.1f));
        
        GameObject rightKnee = CreateJoint("RightKnee", rightThigh.transform,
                                          new Vector3(0, -0.2f, 0),
                                          ArticulationJointType.RevoluteJoint);
        
        GameObject rightShin = CreateLink("RightShin", rightKnee.transform,
                                         new Vector3(0.08f, 0.4f, 0.08f));
        
        // Mirror for left leg
        // Add arms similarly
        // Add head
    }
    
    GameObject CreateLink(string name, Transform parent, Vector3 size)
    {
        GameObject link = GameObject.CreatePrimitive(PrimitiveType.Cube);
        link.name = name;
        link.transform.parent = parent;
        link.transform.localScale = size;
        
        // Add ArticulationBody
        ArticulationBody body = link.AddComponent<ArticulationBody>();
        body.mass = 5.0f;
        
        return link;
    }
    
    GameObject CreateJoint(string name, Transform parent, Vector3 position,
                          ArticulationJointType jointType)
    {
        GameObject joint = new GameObject(name);
        joint.transform.parent = parent;
        joint.transform.localPosition = position;
        
        ArticulationBody body = joint.AddComponent<ArticulationBody>();
        body.jointType = jointType;
        body.anchorRotation = Quaternion.identity;
        
        // Configure joint limits
        if (jointType == ArticulationJointType.RevoluteJoint)
        {
            ArticulationDrive drive = body.xDrive;
            drive.lowerLimit = -90;
            drive.upperLimit = 90;
            drive.stiffness = 10000;
            drive.damping = 100;
            drive.forceLimit = 1000;
            body.xDrive = drive;
        }
        
        return joint;
    }
}
```

## 5.3 Integrating Robot Sensors in Unity

### IMU Sensor Simulation

```csharp
using UnityEngine;

public class IMUSensor : MonoBehaviour
{
    private ROS2Connector rosConnector;
    private Rigidbody rb;
    
    [Header("Sensor Properties")]
    public float updateRate = 100.0f; // Hz
    public bool addNoise = true;
    public float gyroNoise = 0.01f;
    public float accelNoise = 0.1f;
    
    private Vector3 lastVelocity;
    private float updateInterval;
    private float lastUpdateTime;
    
    void Start()
    {
        rosConnector = FindObjectOfType<ROS2Connector>();
        rb = GetComponent<Rigidbody>();
        updateInterval = 1.0f / updateRate;
        lastVelocity = rb.velocity;
    }
    
    void FixedUpdate()
    {
        if (Time.time - lastUpdateTime >= updateInterval)
        {
            // Calculate linear acceleration
            Vector3 acceleration = (rb.velocity - lastVelocity) / Time.fixedDeltaTime;
            acceleration += Physics.gravity;
            
            // Add noise if enabled
            if (addNoise)
            {
                acceleration += new Vector3(
                    Random.Range(-accelNoise, accelNoise),
                    Random.Range(-accelNoise, accelNoise),
                    Random.Range(-accelNoise, accelNoise)
                );
            }
            
            // Calculate angular velocity
            Vector3 angularVel = rb.angularVelocity;
            if (addNoise)
            {
                angularVel += new Vector3(
                    Random.Range(-gyroNoise, gyroNoise),
                    Random.Range(-gyroNoise, gyroNoise),
                    Random.Range(-gyroNoise, gyroNoise)
                );
            }
            
            // Get orientation
            Quaternion orientation = transform.rotation;
            
            // Publish to ROS2
            if (rosConnector != null)
            {
                rosConnector.PublishIMUData(acceleration, angularVel, orientation);
            }
            
            lastVelocity = rb.velocity;
            lastUpdateTime = Time.time;
        }
    }
}
```

### Camera Sensor

```csharp
using UnityEngine;
using Unity.Robotics.ROSTCPConnector;
using RosMessageTypes.Sensor;

public class CameraSensor : MonoBehaviour
{
    private ROSConnection ros;
    private Camera cam;
    
    [Header("Configuration")]
    public string imageTopic = "/humanoid/camera/image_raw";
    public int imageWidth = 640;
    public int imageHeight = 480;
    public float publishRate = 30.0f;
    
    private RenderTexture renderTexture;
    private Texture2D texture2D;
    private float lastPublishTime;
    
    void Start()
    {
        ros = ROSConnection.GetOrCreateInstance();
        cam = GetComponent<Camera>();
        
        // Create render texture
        renderTexture = new RenderTexture(imageWidth, imageHeight, 24);
        cam.targetTexture = renderTexture;
        
        texture2D = new Texture2D(imageWidth, imageHeight, TextureFormat.RGB24, false);
        
        // Register publisher
        ros.RegisterPublisher<ImageMsg>(imageTopic);
    }
    
    void Update()
    {
        if (Time.time - lastPublishTime >= 1.0f / publishRate)
        {
            PublishImage();
            lastPublishTime = Time.time;
        }
    }
    
    void PublishImage()
    {
        // Read pixels from camera
        RenderTexture.active = renderTexture;
        texture2D.ReadPixels(new Rect(0, 0, imageWidth, imageHeight), 0, 0);
        texture2D.Apply();
        RenderTexture.active = null;
        
        // Convert to ROS message
        byte[] imageData = texture2D.GetRawTextureData();
        
        ImageMsg msg = new ImageMsg
        {
            header = new RosMessageTypes.Std.HeaderMsg
            {
                stamp = GetROSTimestamp(),
                frame_id = "camera_link"
            },
            height = (uint)imageHeight,
            width = (uint)imageWidth,
            encoding = "rgb8",
            is_bigendian = 0,
            step = (uint)(imageWidth * 3),
            data = imageData
        };
        
        ros.Publish(imageTopic, msg);
    }
    
    RosMessageTypes.BuiltinInterfaces.TimeMsg GetROSTimestamp()
    {
        return new RosMessageTypes.BuiltinInterfaces.TimeMsg
        {
            sec = (int)Time.time,
            nanosec = (uint)((Time.time % 1) * 1e9)
        };
    }
}
```

### LIDAR Sensor

```csharp
using UnityEngine;
using Unity.Robotics.ROSTCPConnector;
using RosMessageTypes.Sensor;

public class LIDARSensor : MonoBehaviour
{
    private ROSConnection ros;
    
    [Header("LIDAR Configuration")]
    public string scanTopic = "/humanoid/scan";
    public float scanRate = 10.0f;
    public int numRays = 360;
    public float minAngle = -Mathf.PI;
    public float maxAngle = Mathf.PI;
    public float minRange = 0.1f;
    public float maxRange = 30.0f;
    
    [Header("Visualization")]
    public bool showRays = true;
    public Color hitColor = Color.green;
    public Color missColor = Color.red;
    
    private float[] ranges;
    private float lastScanTime;
    
    void Start()
    {
        ros = ROSConnection.GetOrCreateInstance();
        ros.RegisterPublisher<LaserScanMsg>(scanTopic);
        ranges = new float[numRays];
    }
    
    void Update()
    {
        if (Time.time - lastScanTime >= 1.0f / scanRate)
        {
            PerformScan();
            PublishScan();
            lastScanTime = Time.time;
        }
    }
    
    void PerformScan()
    {
        float angleIncrement = (maxAngle - minAngle) / numRays;
        
        for (int i = 0; i < numRays; i++)
        {
            float angle = minAngle + i * angleIncrement;
            Vector3 direction = Quaternion.Euler(0, angle * Mathf.Rad2Deg, 0) * 
                               transform.forward;
            
            RaycastHit hit;
            if (Physics.Raycast(transform.position, direction, out hit, maxRange))
            {
                ranges[i] = hit.distance;
                
                if (showRays)
                {
                    Debug.DrawRay(transform.position, direction * hit.distance, 
                                 hitColor, 0.1f);
                }
            }
            else
            {
                ranges[i] = maxRange;
                
                if (showRays)
                {
                    Debug.DrawRay(transform.position, direction * maxRange, 
                                 missColor, 0.1f);
                }
            }
        }
    }
    
    void PublishScan()
    {
        LaserScanMsg msg = new LaserScanMsg
        {
            header = new RosMessageTypes.Std.HeaderMsg
            {
                stamp = GetROSTimestamp(),
                frame_id = "lidar_link"
            },
            angle_min = minAngle,
            angle_max = maxAngle,
            angle_increment = (maxAngle - minAngle) / numRays,
            time_increment = 0,
            scan_time = 1.0f / scanRate,
            range_min = minRange,
            range_max = maxRange,
            ranges = ranges,
            intensities = new float[numRays] // Optional
        };
        
        ros.Publish(scanTopic, msg);
    }
    
    RosMessageTypes.BuiltinInterfaces.TimeMsg GetROSTimestamp()
    {
        return new RosMessageTypes.BuiltinInterfaces.TimeMsg
        {
            sec = (int)Time.time,
            nanosec = (uint)((Time.time % 1) * 1e9)
        };
    }
}
```

### Force/Torque Sensor

```csharp
using UnityEngine;
using Unity.Robotics.ROSTCPConnector;
using RosMessageTypes.Geometry;

public class ForceTorqueSensor : MonoBehaviour
{
    private ROSConnection ros;
    private ArticulationBody articulationBody;
    
    [Header("Configuration")]
    public string wrenchTopic = "/humanoid/foot/wrench";
    public float publishRate = 100.0f;
    
    private float lastPublishTime;
    
    void Start()
    {
        ros = ROSConnection.GetOrCreateInstance();
        ros.RegisterPublisher<WrenchMsg>(wrenchTopic);
        articulationBody = GetComponent<ArticulationBody>();
    }
    
    void FixedUpdate()
    {
        if (Time.time - lastPublishTime >= 1.0f / publishRate)
        {
            PublishWrench();
            lastPublishTime = Time.time;
        }
    }
    
    void PublishWrench()
    {
        // Get contact forces
        Vector3 totalForce = Vector3.zero;
        Vector3 totalTorque = Vector3.zero;
        
        if (articulationBody != null)
        {
            // Calculate forces from articulation body
            totalForce = articulationBody.velocity * articulationBody.mass;
            totalTorque = articulationBody.angularVelocity * articulationBody.inertiaTensor.x;
        }
        
        WrenchMsg msg = new WrenchMsg
        {
            force = new Vector3Msg
            {
                x = totalForce.x,
                y = totalForce.y,
                z = totalForce.z
            },
            torque = new Vector3Msg
            {
                x = totalTorque.x,
                y = totalTorque.y,
                z = totalTorque.z
            }
        };
        
        ros.Publish(wrenchTopic, msg);
    }
}
```

## 5.4 Visualizing Robot Movements and Interactions

### Joint Controller with Visual Feedback

```csharp
using UnityEngine;
using TMPro;

public class JointVisualizer : MonoBehaviour
{
    [Header("Joint Configuration")]
    public ArticulationBody joint;
    public string jointName;
    
    [Header("Visualization")]
    public bool showJointAxis = true;
    public bool showJointLimits = true;
    public Color axisColor = Color.blue;
    public Color limitColor = Color.yellow;
    public float axisLength = 0.2f;
    
    [Header("UI")]
    public TextMeshProUGUI angleDisplay;
    public TextMeshProUGUI velocityDisplay;
    public TextMeshProUGUI torqueDisplay;
    
    private float currentAngle;
    private float currentVelocity;
    private float currentTorque;
    
    void Update()
    {
        if (joint != null)
        {
            // Get joint state
            currentAngle = joint.jointPosition[0] * Mathf.Rad2Deg;
            currentVelocity = joint.jointVelocity[0] * Mathf.Rad2Deg;
            currentTorque = joint.jointForce[0];
            
            // Update UI
            if (angleDisplay != null)
                angleDisplay.text = $"{jointName} Angle: {currentAngle:F2}°";
            if (velocityDisplay != null)
                velocityDisplay.text = $"Velocity: {currentVelocity:F2}°/s";
            if (torqueDisplay != null)
                torqueDisplay.text = $"Torque: {currentTorque:F2} Nm";
            
            // Draw visualization
            if (showJointAxis)
                DrawJointAxis();
            if (showJointLimits)
                DrawJointLimits();
        }
    }
    
    void DrawJointAxis()
    {
        Vector3 axisDirection = joint.transform.TransformDirection(Vector3.right);
        Debug.DrawRay(joint.transform.position, axisDirection * axisLength, axisColor);
    }
    
    void DrawJointLimits()
    {
        ArticulationDrive drive = joint.xDrive;
        float lowerLimit = drive.lowerLimit * Mathf.Deg2Rad;
        float upperLimit = drive.upperLimit * Mathf.Deg2Rad;
        
        // Draw limit arcs
        Vector3 lowerDir = Quaternion.Euler(lowerLimit, 0, 0) * Vector3.forward;
        Vector3 upperDir = Quaternion.Euler(upperLimit, 0, 0) * Vector3.forward;
        
        Debug.DrawRay(joint.transform.position, lowerDir * axisLength, limitColor);
        Debug.DrawRay(joint.transform.position, upperDir * axisLength, limitColor);
    }
}
```

### Robot Dashboard UI

```csharp
using UnityEngine;
using UnityEngine.UI;
using TMPro;

public class RobotDashboard : MonoBehaviour
{
    [Header("Robot Reference")]
    public GameObject robot;
    
    [Header("UI Elements")]
    public TextMeshProUGUI positionText;
    public TextMeshProUGUI orientationText;
    public TextMeshProUGUI velocityText;
    public Slider batterySlider;
    public TextMeshProUGUI batteryText;
    public TextMeshProUGUI statusText;
    public Image connectionIndicator;
    
    [Header("Telemetry")]
    public LineRenderer pathRenderer;
    public int maxPathPoints = 1000;
    
    private Vector3[] pathPoints;
    private int pathIndex = 0;
    private Transform robotTransform;
    private Rigidbody robotRb;
    
    void Start()
    {
        if (robot != null)
        {
            robotTransform = robot.transform;
            robotRb = robot.GetComponent<Rigidbody>();
        }
        
        pathPoints = new Vector3[maxPathPoints];
        if (pathRenderer != null)
        {
            pathRenderer.positionCount = 0;
        }
    }
    
    void Update()
    {
        UpdateTelemetry();
        UpdatePath();
    }
    
    void UpdateTelemetry()
    {
        if (robotTransform == null) return;
        
        // Position
        Vector3 pos = robotTransform.position;
        positionText.text = $"Position: ({pos.x:F2}, {pos.y:F2}, {pos.z:F2})";
        
        // Orientation (Euler angles)
        Vector3 rot = robotTransform.eulerAngles;
        orientationText.text = $"Rotation: ({rot.x:F1}°, {rot.y:F1}°, {rot.z:F1}°)";
        
        // Velocity
        if (robotRb != null)
        {
            Vector3 vel = robotRb.velocity;
            velocityText.text = $"Velocity: {vel.magnitude:F2} m/s";
        }
        
        // Connection status
        bool connected = ROSConnection.GetOrCreateInstance().HasConnectionThread;
        connectionIndicator.color = connected ? Color.green : Color.red;
        statusText.text = connected ? "Connected" : "Disconnected";
    }
    
    void UpdatePath()
    {
        if (robotTransform == null || pathRenderer == null) return;
        
        // Record path every 0.1 seconds
        if (Time.frameCount % 6 == 0)
        {
            pathPoints[pathIndex] = robotTransform.position;
            pathIndex = (pathIndex + 1) % maxPathPoints;
            
            // Update line renderer
            int count = Mathf.Min(pathIndex, maxPathPoints);
            pathRenderer.positionCount = count;
            pathRenderer.SetPositions(pathPoints);
        }
    }
    
    public void UpdateBattery(float percentage)
    {
        batterySlider.value = percentage;
        batteryText.text = $"Battery: {percentage:F1}%";
        
        // Change color based on level
        Image fillImage = batterySlider.fillRect.GetComponent<Image>();
        if (percentage > 50)
            fillImage.color = Color.green;
        else if (percentage > 20)
            fillImage.color = Color.yellow;
        else
            fillImage.color = Color.red;
    }
}
```

### Trajectory Visualization

```csharp
using UnityEngine;
using System.Collections.Generic;

public class TrajectoryVisualizer : MonoBehaviour
{
    [Header("Configuration")]
    public bool showPlannedPath = true;
    public bool showExecutedPath = true;
    public Color plannedPathColor = new Color(0, 1, 0, 0.5f);
    public Color executedPathColor = new Color(0, 0, 1, 0.8f);
    public float pathWidth = 0.05f;
    
    private LineRenderer plannedLine;
    private LineRenderer executedLine;
    private List<Vector3> plannedPoints = new List<Vector3>();
    private List<Vector3> executedPoints = new List<Vector3>();
    
    void Start()
    {
        SetupLineRenderers();
    }
    
    void SetupLineRenderers()
    {
        // Planned path
        GameObject plannedObj = new GameObject("PlannedPath");
        plannedObj.transform.parent = transform;
        plannedLine = plannedObj.AddComponent<LineRenderer>();
        plannedLine.material = new Material(Shader.Find("Sprites/Default"));
        plannedLine.startColor = plannedPathColor;
        plannedLine.endColor = plannedPathColor;
        plannedLine.startWidth = pathWidth;
        plannedLine.endWidth = pathWidth;
        
        // Executed path
        GameObject executedObj = new GameObject("ExecutedPath");
        executedObj.transform.parent = transform;
        executedLine = executedObj.AddComponent<LineRenderer>();
        executedLine.material = new Material(Shader.Find("Sprites/Default"));
        executedLine.startColor = executedPathColor;
        executedLine.endColor = executedPathColor;
        executedLine.startWidth = pathWidth;
        executedLine.endWidth = pathWidth;
    }
    
    public void SetPlannedPath(Vector3[] waypoints)
    {
        plannedPoints.Clear();
        plannedPoints.AddRange(waypoints);
        
        if (showPlannedPath)
        {
            plannedLine.positionCount = plannedPoints.Count;
            plannedLine.SetPositions(plannedPoints.ToArray());
        }
    }
    
    public void AddExecutedPoint(Vector3 point)
    {
        executedPoints.Add(point);
        
        if (showExecutedPath)
        {
            executedLine.positionCount = executedPoints.Count;
            executedLine.SetPositions(executedPoints.ToArray());
        }
    }
    
    public void ClearPaths()
    {
        plannedPoints.Clear();
        executedPoints.Clear();
        plannedLine.positionCount = 0;
        executedLine.positionCount = 0;
    }
}
```

### Interactive Robot Control

```csharp
using UnityEngine;
using UnityEngine.UI;

public class InteractiveController : MonoBehaviour
{
    [Header("Robot Reference")]
    public GameObject robot;
    public ArticulationBody[] joints;
    
    [Header("Control Mode")]
    public enum ControlMode { Manual, Autonomous, Teleoperation }
    public ControlMode currentMode = ControlMode.Manual;
    
    [Header("UI")]
    public Slider[] jointSliders;
    public Toggle autonomousToggle;
    public Button resetButton;
    
    void Start()
    {
        SetupUI();
    }
    
    void SetupUI()
    {
        // Setup joint sliders
        for (int i = 0; i < jointSliders.Length && i < joints.Length; i++)
        {
            int index = i;
            ArticulationDrive drive = joints[i].xDrive;
            
            jointSliders[i].minValue = drive.lowerLimit;
            jointSliders[i].maxValue = drive.upperLimit;
            jointSliders[i].value = 0;
            
            jointSliders[i].onValueChanged.AddListener((value) => 
            {
                SetJointTarget(index, value);
            });
        }
        
        // Setup mode toggle
        autonomousToggle?.onValueChanged.AddListener((isOn) =>
        {
            currentMode = isOn ? ControlMode.Autonomous : ControlMode.Manual;
        });
        
        // Setup reset button
        resetButton?.onClick.AddListener(ResetRobot);
    }
    
    void SetJointTarget(int jointIndex, float targetAngle)
    {
        if (currentMode != ControlMode.Manual) return;
        
        ArticulationBody joint = joints[jointIndex];
        ArticulationDrive drive = joint.xDrive;
        drive.target = targetAngle;
        joint.xDrive = drive;
    }
    
    void ResetRobot()
    {
        // Reset all joints to zero
        foreach (ArticulationBody joint in joints)
        {
            ArticulationDrive drive = joint.xDrive;
            drive.target = 0;
            joint.xDrive = drive;
        }
        
        // Reset robot position
        robot.transform.position = Vector3.zero;
        robot.transform.rotation = Quaternion.identity;
        
        // Reset sliders
        foreach (Slider slider in jointSliders)
        {
            slider.value = 0;
        }
    }
}
```

### Environment Interaction Visualization

```csharp
using UnityEngine;

public class ContactVisualizer : MonoBehaviour
{
    [Header("Visualization")]
    public bool showContactPoints = true;
    public bool showContactForces = true;
    public Color contactColor = Color.red;
    public float forceScale = 0.01f;
    public float contactMarkerSize = 0.05f;
    
    private List<ContactPoint> currentContacts = new List<ContactPoint>();
    
    void OnCollisionStay(Collision collision)
    {
        if (showContactPoints || showContactForces)
        {
            foreach (ContactPoint contact in collision.contacts)
            {
                if (showContactPoints)
                {
                    DrawContactPoint(contact.point);
                }
                
                if (showContactForces)
                {
                    DrawContactForce(contact.point, contact.normal, 
                                   collision.impulse.magnitude);
                }
            }
        }
    }
    
    void DrawContactPoint(Vector3 point)
    {
        Debug.DrawRay(point + Vector3.up * contactMarkerSize, 
                     Vector3.down * contactMarkerSize * 2, contactColor);
        Debug.DrawRay(point + Vector3.right * contactMarkerSize, 
                     Vector3.left * contactMarkerSize * 2, contactColor);
        Debug.DrawRay(point + Vector3.forward * contactMarkerSize, 
                     Vector3.back * contactMarkerSize * 2, contactColor);
    }
    
    void DrawContactForce(Vector3 point, Vector3 normal, float magnitude)
    {
        Vector3 forceVector = normal * magnitude * forceScale;
        Debug.DrawRay(point, forceVector, Color.yellow);
    }
}
```

### Time-Series Data Visualization

```csharp
using UnityEngine;
using UnityEngine.UI;
using System.Collections.Generic;

public class DataPlotter : MonoBehaviour
{
    [Header("Configuration")]
    public RectTransform plotArea;
    public int maxDataPoints = 100;
    public float timeWindow = 10.0f; // seconds
    
    [Header("Visual")]
    public Color lineColor = Color.cyan;
    public float lineWidth = 2.0f;
    
    private LineRenderer lineRenderer;
    private Queue<float> dataQueue = new Queue<float>();
    private Queue<float> timeQueue = new Queue<float>();
    
    void Start()
    {
        SetupPlot();
    }
    
    void SetupPlot()
    {
        GameObject lineObj = new GameObject("PlotLine");
        lineObj.transform.SetParent(plotArea);
        lineRenderer = lineObj.AddComponent<LineRenderer>();
        lineRenderer.material = new Material(Shader.Find("Sprites/Default"));
        lineRenderer.startColor = lineColor;
        lineRenderer.endColor = lineColor;
        lineRenderer.startWidth = lineWidth;
        lineRenderer.endWidth = lineWidth;
        lineRenderer.useWorldSpace = false;
    }
    
    public void AddDataPoint(float value)
    {
        float currentTime = Time.time;
        
        // Add new point
        dataQueue.Enqueue(value);
        timeQueue.Enqueue(currentTime);
        
        // Remove old points outside time window
        while (timeQueue.Count > 0 && 
               currentTime - timeQueue.Peek() > timeWindow)
        {
            dataQueue.Dequeue();
            timeQueue.Dequeue();
        }
        
        // Limit to max points
        while (dataQueue.Count > maxDataPoints)
        {
            dataQueue.Dequeue();
            timeQueue.Dequeue();
        }
        
        UpdatePlot();
    }
    
    void UpdatePlot()
    {
        if (dataQueue.Count < 2) return;
        
        float[] dataArray = dataQueue.ToArray();
        float[] timeArray = timeQueue.ToArray();
        
        // Normalize data
        float minData = Mathf.Min(dataArray);
        float maxData = Mathf.Max(dataArray);
        float dataRange = maxData - minData;
        if (dataRange < 0.001f) dataRange = 1.0f;
        
        float timeRange = timeArray[timeArray.Length - 1] - timeArray[0];
        if (timeRange < 0.001f) timeRange = 1.0f;
        
        // Create line points
        Vector3[] points = new Vector3[dataArray.Length];
        float width = plotArea.rect.width;
        float height = plotArea.rect.height;
        
        for (int i = 0; i < dataArray.Length; i++)
        {
            float x = ((timeArray[i] - timeArray[0]) / timeRange) * width;
            float y = ((dataArray[i] - minData) / dataRange) * height;
            points[i] = new Vector3(x, y, 0);
        }
        
        lineRenderer.positionCount = points.Length;
        lineRenderer.SetPositions(points);
    }
}
```

## Exercises

### Exercise 1: Create a Unity Scene Replicating a Room

**Objective:** Build a realistic indoor environment for robot simulation and testing.

**Requirements:**
1. Create a room with dimensions 5m × 5m × 3m (height)
2. Add furniture: table, chairs, shelves
3. Include proper lighting and materials
4. Add obstacles and navigation challenges
5. Implement collision detection

**Step-by-step guide:**

**Step 1: Create Basic Room Structure**

1. In Unity, create new empty GameObject named "Room"
2. Create floor, walls, and ceiling using ProBuilder or primitives

```csharp
using UnityEngine;

public class RoomBuilder : MonoBehaviour
{
    [Header("Room Dimensions")]
    public float width = 5.0f;
    public float length = 5.0f;
    public float height = 3.0f;
    
    [Header("Materials")]
    public Material floorMaterial;
    public Material wallMaterial;
    public Material ceilingMaterial;
    
    void Start()
    {
        BuildRoom();
    }
    
    void BuildRoom()
    {
        // Create floor
        GameObject floor = GameObject.CreatePrimitive(PrimitiveType.Cube);
        floor.name = "Floor";
        floor.transform.parent = transform;
        floor.transform.localPosition = new Vector3(0, -0.05f, 0);
        floor.transform.localScale = new Vector3(width, 0.1f, length);
        if (floorMaterial != null)
            floor.GetComponent<Renderer>().material = floorMaterial;
        
        // Create walls
        CreateWall("WallNorth", new Vector3(0, height/2, length/2), 
                   new Vector3(width, height, 0.1f));
        CreateWall("WallSouth", new Vector3(0, height/2, -length/2), 
                   new Vector3(width, height, 0.1f));
        CreateWall("WallEast", new Vector3(width/2, height/2, 0), 
                   new Vector3(0.1f, height, length));
        CreateWall("WallWest", new Vector3(-width/2, height/2, 0), 
                   new Vector3(0.1f, height, length));
        
        // Create ceiling
        GameObject ceiling = GameObject.CreatePrimitive(PrimitiveType.Cube);
        ceiling.name = "Ceiling";
        ceiling.transform.parent = transform;
        ceiling.transform.localPosition = new Vector3(0, height + 0.05f, 0);
        ceiling.transform.localScale = new Vector3(width, 0.1f, length);
        if (ceilingMaterial != null)
            ceiling.GetComponent<Renderer>().material = ceilingMaterial;
    }
    
    void CreateWall(string name, Vector3 position, Vector3 scale)
    {
        GameObject wall = GameObject.CreatePrimitive(PrimitiveType.Cube);
        wall.name = name;
        wall.transform.parent = transform;
        wall.transform.localPosition = position;
        wall.transform.localScale = scale;
        if (wallMaterial != null)
            wall.GetComponent<Renderer>().material = wallMaterial;
    }
}
```

**Step 2: Add Furniture**

Create a furniture prefab script:

```csharp
using UnityEngine;

public class FurnitureSpawner : MonoBehaviour
{
    [System.Serializable]
    public class Furniture
    {
        public string name;
        public Vector3 position;
        public Vector3 scale;
        public Color color;
    }
    
    public Furniture[] furnitureList;
    
    void Start()
    {
        SpawnFurniture();
    }
    
    void SpawnFurniture()
    {
        foreach (Furniture item in furnitureList)
        {
            GameObject obj = GameObject.CreatePrimitive(PrimitiveType.Cube);
            obj.name = item.name;
            obj.transform.parent = transform;
            obj.transform.localPosition = item.position;
            obj.transform.localScale = item.scale;
            
            Material mat = new Material(Shader.Find("Standard"));
            mat.color = item.color;
            obj.GetComponent<Renderer>().material = mat;
            
            // Add rigidbody for physics (make kinematic for static furniture)
            Rigidbody rb = obj.AddComponent<Rigidbody>();
            rb.isKinematic = true;
        }
    }
}
```

**Step 3: Add Lighting**

Configure realistic lighting:

```csharp
using UnityEngine;

public class RoomLighting : MonoBehaviour
{
    void Start()
    {
        SetupLighting();
    }
    
    void SetupLighting()
    {
        // Main ceiling light
        GameObject mainLight = new GameObject("CeilingLight");
        mainLight.transform.parent = transform;
        mainLight.transform.localPosition = new Vector3(0, 2.8f, 0);
        
        Light light = mainLight.AddComponent<Light>();
        light.type = LightType.Point;
        light.range = 8.0f;
        light.intensity = 2.0f;
        light.color = new Color(1.0f, 0.95f, 0.8f); // Warm white
        
        // Add shadows
        light.shadows = LightShadows.Soft;
        
        // Optional: Add window light
        GameObject windowLight = new GameObject("WindowLight");
        windowLight.transform.parent = transform;
        windowLight.transform.localPosition = new Vector3(2, 1.5f, 2.5f);
        windowLight.transform.rotation = Quaternion.Euler(50, -30, 0);
        
        Light wLight = windowLight.AddComponent<Light>();
        wLight.type = LightType.Spot;
        wLight.range = 10.0f;
        wLight.intensity = 1.5f;
        wLight.color = new Color(0.9f, 0.95f, 1.0f); // Cool daylight
        wLight.spotAngle = 60;
    }
}
```

**Tasks to complete:**
- [ ] Build room structure with proper dimensions
- [ ] Add at least 5 furniture items (table, chairs, shelf, etc.)
- [ ] Configure realistic materials and textures
- [ ] Set up lighting with at least 2 light sources
- [ ] Test navigation space for robot
- [ ] Add collision layers for proper physics

### Exercise 2: Import Humanoid Robot and Simulate Walking

**Objective:** Import a humanoid robot model into Unity and implement a walking controller with visualization.

**Requirements:**
1. Import or create a humanoid robot model
2. Configure ArticulationBody components for joints
3. Implement a walking gait controller
4. Add sensor visualization (IMU, cameras, LIDAR)
5. Connect to ROS2 for bidirectional communication
6. Create UI dashboard for monitoring

**Starter code:**

```csharp
using UnityEngine;
using Unity.Robotics.ROSTCPConnector;
using RosMessageTypes.Sensor;

public class HumanoidWalkingController : MonoBehaviour
{
    [Header("Robot Configuration")]
    public ArticulationBody rootBody;
    public ArticulationBody[] legJoints; // 0-3: Right leg, 4-7: Left leg
    
    [Header("Walking Parameters")]
    public float stepFrequency = 1.0f;
    public float stepHeight = 0.1f;
    public float stepLength = 0.15f;
    public float hipSwing = 20.0f; // degrees
    
    [Header("Balance")]
    public float balanceStiffness = 10000f;
    public float balanceDamping = 1000f;
    
    [Header("Sensors")]
    public IMUSensor imuSensor;
    public CameraSensor cameraSensor;
    public LIDARSensor lidarSensor;
    
    private float walkingPhase = 0.0f;
    private bool isWalking = false;
    private ROSConnection ros;
    
    void Start()
    {
        // TODO: Initialize ROS connection
        ros = ROSConnection.GetOrCreateInstance();
        
        // TODO: Subscribe to walking commands
        ros.Subscribe<RosMessageTypes.Std.BoolMsg>("/humanoid/start_walking", 
                                                    StartWalkingCallback);
        
        // TODO: Configure joint drives
        ConfigureJoints();
    }
    
    void StartWalkingCallback(RosMessageTypes.Std.BoolMsg msg)
    {
        isWalking = msg.data;
        Debug.Log($"Walking: {isWalking}");
    }
    
    void ConfigureJoints()
    {
        // TODO: Set up joint parameters
        foreach (ArticulationBody joint in legJoints)
        {
            ArticulationDrive drive = joint.xDrive;
            drive.stiffness = balanceStiffness;
            drive.damping = balanceDamping;
            drive.forceLimit = float.MaxValue;
            joint.xDrive = drive;
        }
    }
    
    void FixedUpdate()
    {
        if (isWalking)
        {
            UpdateWalkingGait();
        }
    }
    
    void UpdateWalkingGait()
    {
        // TODO: Implement walking gait
        // Calculate joint angles based on walking phase
        
        float t = walkingPhase;
        
        // Right leg (indices 0-3: hip_pitch, hip_roll, knee, ankle)
        float rightHipPitch = Mathf.Sin(t) * hipSwing;
        float rightKnee = Mathf.Max(0, Mathf.Sin(t) * 60); // Bend knee during swing
        float rightAnkle = -rightHipPitch * 0.5f;
        
        // Left leg (indices 4-7)
        float leftHipPitch = Mathf.Sin(t + Mathf.PI) * hipSwing;
        float leftKnee = Mathf.Max(0, Mathf.Sin(t + Mathf.PI) * 60);
        float leftAnkle = -leftHipPitch * 0.5f;
        
        // TODO: Apply joint targets
        SetJointTarget(legJoints[0], rightHipPitch);
        SetJointTarget(legJoints[2], rightKnee);
        SetJointTarget(legJoints[3], rightAnkle);
        
        SetJointTarget(legJoints[4], leftHipPitch);
        SetJointTarget(legJoints[6], leftKnee);
        SetJointTarget(legJoints[7], leftAnkle);
        
        // Update phase
        walkingPhase += 2 * Mathf.PI * stepFrequency * Time.fixedDeltaTime;
        if (walkingPhase > 2 * Mathf.PI)
            walkingPhase -= 2 * Mathf.PI;
    }
    
    void SetJointTarget(ArticulationBody joint, float angleDegrees)
    {
        ArticulationDrive drive = joint.xDrive;
        drive.target = angleDegrees;
        joint.xDrive = drive;
    }
    
    // TODO: Implement balance control using IMU feedback
    // TODO: Add obstacle avoidance using LIDAR
    // TODO: Create visualization for joint states
}
```

**Testing checklist:**
- [ ] Robot model imports correctly
- [ ] All joints are properly configured
- [ ] Robot can stand upright
- [ ] Walking gait is stable
- [ ] Robot maintains balance
- [ ] Sensors publish data to ROS2
- [ ] UI dashboard displays telemetry
- [ ] Robot responds to start/stop commands

**Bonus challenges:**
- Implement turning while walking
- Add dynamic balance using IMU feedback
- Create smooth transitions between standing and walking
- Implement obstacle avoidance during walking
- Add terrain adaptation for slopes

## Summary

In this chapter, you learned:
- The concept and importance of Digital Twins for Physical AI
- How to set up Unity for high-fidelity robot simulation
- Integrating various sensors (IMU, camera, LIDAR, F/T sensors)
- Creating interactive visualizations and dashboards
- Implementing bidirectional ROS2 communication
- Building realistic environments for testing

**Key differences from traditional simulation:**
- Digital Twins maintain real-time connection to physical robots
- Emphasis on visualization and monitoring vs testing
- Bidirectional data flow enables remote operation
- Support for analytics and predictive maintenance

## Additional Resources

- [Unity Robotics Hub](https://github.com/Unity-Technologies/Unity-Robotics-Hub)
- [Unity Manual](https://docs.unity3d.com/Manual/index.html)
- [ArticulationBody Documentation](https://docs.unity3d.com/Manual/class-ArticulationBody.html)
- [ROS-TCP-Connector](https://github.com/Unity-Technologies/ROS-TCP-Connector)
- [Digital Twin Consortium](https://www.digitaltwinconsortium.org/)
-