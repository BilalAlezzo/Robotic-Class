# ROS Fundamentals — Notes & Solutions

 Name: Bilal Alezzo

My write-up and answers for the **ROS Fundamentals** worksheet covering ROS basics, nodes, topics, services, TCP vs. UDP, and DDS. Kept explanations practical and focused on how these actually behave on real robots.

## Part 1

### Q1. What is ROS, and why use it instead of building from scratch?

ROS (Robot Operating System) isn't actually an operating system like Linux or Windows—it's a middleware framework and ecosystem that runs on top of an OS (usually Ubuntu). It gives you a standard way to split a robot's software into small, independent programs that can pass messages to each other, plus a bunch of ready-made tools and libraries.

If you tried to write everything from scratch for a robot, you'd end up reinventing the wheel every time: custom socket code just to get two processes talking, custom hardware drivers for every sensor, custom visualizers to see what the robot is doing, and custom logging tools to debug crashes. With ROS, you get:

* **Ready-made communication plumbing** (pub/sub, services, actions) so you don't have to hand-roll networking code.

* **Modularity** — you can swap out a simulated LiDAR for a real one, or replace a path planner, without rewriting the rest of the codebase.

* **Community packages** for stuff that's already been solved well (SLAM, Nav2, TF transforms, MoveIt, hardware drivers).

* **Debugging & visualization tools** like RViz, Gazebo, `rqt`, and `rosbag` that save hours when something behaves weirdly.

### Q2. What is a ROS node? Three examples in a mobile robot

A **node** is just a single executable process that does one focused job in the robot system. Instead of stuffing everything into one giant script, you break it up so each node handles its own piece and talks to the others over ROS interfaces.

Three common nodes on a mobile robot:

1. **LiDAR driver node** — reads raw distance scans from the LiDAR sensor over USB/Ethernet and publishes them for other nodes to use.

2. **Localization node** — combines wheel odometry, IMU, and sensor scans to estimate where the robot is on the map.

3. **Motor controller node** — listens to velocity commands and translates them into actual PWM or CAN signals for the wheel motors.

### Q3. Publisher vs. Subscriber

* A **publisher** is a node that *sends out* data onto a named channel (a topic). It doesn't care who's listening—or even if anyone is listening at all.

* A **subscriber** is a node that *listens to* a topic to receive that data whenever a new message shows up. It doesn't need to know which specific node produced the message.

The nice part about this setup is that they're completely decoupled. You can start, stop, or swap either side without crashing the other.

### Q4. Topic or Service?

* **Continuously publishing camera images → Topic.** Cameras push frames over and over (e.g., 30 times a second). You want a continuous stream that multiple nodes (object detection, recording, visualization) can tap into without asking for each frame one by one.

* **Requesting the battery percentage once → Service.** You only need a single answer right when you ask for it, so a one-shot request/response call makes way more sense than constantly streaming a value you don't need right now.

* **Continuously publishing the robot's position → Topic.** Position updates constantly as the robot moves, and multiple subsystems (navigation, logging, UI) usually need those live updates continuously.

* **Requesting a robot to reset its configuration → Service.** It's a discrete action that runs once, and you usually want confirmation back (`success: true/false` plus maybe a status message) so you know it actually worked.

### Q5. True or False (with corrections)

* **A ROS topic can have multiple subscribers.** → **True.** That's one of the main reasons topics are so useful—one sensor node can feed ten different consumers at once.

* **UDP guarantees the delivery of every packet.** → **False.** *Correction:* UDP is a connectionless, best-effort protocol. It does **not** guarantee delivery—packets can get dropped, duplicated, or arrive out of order, and UDP won't ask for them again. (TCP is the one that guarantees delivery under normal connection conditions.)

* **TCP establishes a connection before transferring data.** → **True.** It does a three-way handshake (`SYN`, `SYN-ACK`, `ACK`) before sending application data.

* **A ROS node can be both a publisher and a subscriber.** → **True.** Most processing nodes are—for example, a perception node subscribes to `/camera/image_raw`, runs inference, and publishes bounding boxes to `/detected_objects`.

* **ROS services are designed primarily for continuous data streaming.** → **False.** *Correction:* Services are meant for occasional, one-off request/response interactions. **Topics** are designed for continuous data streaming.

## Part 2

### Q6. Topic-based vs. Service-based communication

* **Communication model:** Topics use a **publish/subscribe** (many-to-many) model. Any number of publishers can write to a topic, and any number of subscribers can listen. Services use a **client/server** (one-to-one per call) model, where one client sends a request to a single service server.

* **Response mechanism:** Topics are **one-way**—the publisher fires off messages and gets no reply confirming who got them or what they did. Services are **two-way (request/response)**—the client sends a request and expects a structured response back from the server (like a boolean success flag or a computed result).

* **Suitable applications:** Use **topics** for continuous streams and broadcast data: camera feeds, LiDAR scans, IMU readings, wheel odometry, velocity commands (`/cmd_vel`). Use **services** for quick, discrete actions or queries: toggling an LED, resetting odometry, clearing a costmap, asking for a single battery check, or saving a map.

### Q7. TCP vs. UDP Comparison

| Feature | TCP | UDP | 
| ----- | ----- | ----- | 
| Connection establishment | Yes — sets up a connection first using a 3-way handshake | No — connectionless, just starts sending packets | 
| Guaranteed delivery under normal connection operation | Yes — uses acknowledgments (ACKs) to confirm arrival | No — best-effort delivery, dropped packets stay dropped | 
| Packet ordering | Yes — sequence numbers keep packets in the exact order sent | No — packets can arrive out of order | 
| Retransmission | Yes — automatically resends lost or unacknowledged packets | No — no automatic retransmission at the transport layer | 
| Communication overhead | Higher — larger headers, handshake, ACKs, flow & congestion control | Lower — tiny header, minimal protocol state and delay | 

### Q8. LiDAR Communication Diagram (20 scans/sec)

One `LiDAR Node` publishes to `/scan` at 20 Hz, and all three consumer nodes subscribe to that single topic. That way the LiDAR driver only has to do the publishing work once, even though three different nodes need the data.

```
flowchart TD
    L["LiDAR Node (20 Hz)"] -->|publishes| T(["/scan"])
    T -->|subscribes| LOC["Localization Node"]
    T -->|subscribes| MAP["Mapping Node"]
    T -->|subscribes| OBS["Obstacle Detection Node"]


```

### Q9. What is DDS, what does it do in ROS 2, and can nodes talk across computers?

**DDS (Data Distribution Service)** is an industry-standard publish/subscribe middleware specification used for real-time distributed systems. In ROS 1, you had to run a central `roscore` master to introduce nodes to each other—if `roscore` died, new connections broke.

In **ROS 2**, DDS replaces that central master completely. Under the hood, DDS handles:

* **Automatic discovery** — nodes find each other on the network automatically without a central coordinator.

* **Data serialization & transport** — turning ROS messages into bytes and moving them over the network (typically over UDP, sometimes TCP or shared memory locally).

* **Quality of Service (QoS)** — letting you tune behavior per topic, like `Reliable` vs. `Best Effort`, queue depth (`Keep Last`), and `Transient Local` durability (so late-joining subscribers can still grab the last message).

**Can two ROS 2 nodes on different computers communicate?**
Yes. As long as both machines are on the same reachable network (same subnet/LAN, or routed properly with multicast allowed), use the same `ROS_DOMAIN_ID`, and firewalls aren't blocking the DDS ports, nodes on Machine A and Machine B will automatically discover each other via DDS and pass topics/services just like they were running on the same laptop.

### Q10. Live Camera Stream Over an Unreliable Wireless Network

* **If TCP is used:** Whenever a packet gets lost over Wi-Fi, TCP stops passing newer packets up to the application until the missing packet is retransmitted and received (head-of-line blocking). For a live camera feed, that means noticeable lag, stuttering, and a growing backlog of **old** frames—so the robot ends up reacting to where things *were* half a second ago.

* **If UDP is used:** Lost packets are just dropped. The stream keeps moving with minimal delay and jumps straight to the newest frame coming in. You might see a missing frame or a brief visual glitch/artifact (depending on compression), but you stay caught up with real time.

* **Which protocol is better here?** **UDP** (which in ROS 2 corresponds to using `Best Effort` QoS). When you're steering or detecting obstacles from a live camera, a slightly glitchy or occasionally skipped frame *right now* is way more useful than a crystal-clear frame that arrived late.

## Part 3

### Q11. Analyzing the `/scan` System Diagram

From the diagram, `LiDAR Node` publishes to `/scan`, and `Localization`, `Mapping`, and `Obstacle detection` all subscribe to `/scan`.

* **If the `Mapping` node crashes:** Everything else keeps running just fine. `LiDAR Node` keeps publishing to `/scan`, and both `Localization` and `Obstacle detection` keep getting their scans without noticing that `Mapping` died. That's the payoff of decoupled pub/sub—there's no hard dependency between sibling subscribers.

* **If the `LiDAR` node crashes:** No new scans are published to `/scan`. The three subscriber nodes won't necessarily crash on their own (they'll just stay alive waiting for messages), *but* they'll starve for fresh data. In practice, localization will drift, mapping will freeze, and obstacle detection will go blind—so the robot's safety logic should detect stale/missing `/scan` messages and trigger a stop.

* **Can another subscriber join `/scan` while the system is running?** Yes. Because of dynamic discovery (DDS in ROS 2, or the master/registration step in ROS 1), you can launch a brand-new node (like a logger or RViz) mid-run, subscribe to `/scan`, and it'll start receiving the stream right away without restarting the LiDAR node or any existing subscribers.

### Q12. Stale Velocity Commands Arriving Out of Order

* **Why this could be dangerous:** Suppose the robot was told to drive forward at `1.0 m/s`, then an obstacle appeared and the controller sent `0.0 m/s` (stop). If the old `1.0 m/s` command gets delayed and arrives *after* the stop command, the robot overwrites the stop and lurches straight into the obstacle. Even in milder cases, oscillating between old and new speeds causes jerky motion, instability, and hardware wear.

* **TCP vs. UDP behavior:**

  * **TCP** guarantees in-order delivery, so it won't deliver the old command *after* the newer one. Instead, when the old packet is delayed/lost, TCP holds back the newer stop command in a buffer until the old one arrives. That means the robot keeps doing whatever it was doing before while waiting on the retransmission—which is also dangerous in a real-time loop.

  * **UDP** doesn't wait around or enforce ordering. The newer command arrives first, and the delayed old command can show up right after and overwrite it unless your application checks timestamps or sequence numbers and throws away stale commands.

* **Why guaranteed delivery alone isn't enough for real-time robotics:** "Guaranteed delivery" only promises *eventually*, not *on time*. For a robot moving in the physical world, a perfectly intact command that shows up 500 ms late is useless—or actively harmful. Real-time control cares about **freshness and bounded latency** just as much as delivery (plus safety watchdogs, timestamps, and local deadman timeouts that stop the motors if fresh commands stop arriving).

### Q13. Two ROS 2 Robots on the Same Wi-Fi Network

* **How nodes discover each other:** If both robots sit on the same Wi-Fi LAN and share the same `ROS_DOMAIN_ID` (default is `0`), DDS automatically broadcasts discovery traffic (typically UDP multicast via RTPS) so nodes on Robot 1 and Robot 2 find each other automatically—no extra setup needed.

* **What goes wrong with identical topic names:** If both robots publish to `/camera/image_raw`, `/odom`, and subscribe to `/cmd_vel`, their messages collide on the exact same topics. Robot 1's navigation node ends up trying to fuse Robot 2's camera feed with its own LiDAR, or a velocity command meant for Robot 1 makes Robot 2 spin into a wall. Total mess.

* **How to organize them to avoid collisions:**

  * **Namespaces (best if they need to share data):** Put each robot under its own prefix—`/robot1/camera/image_raw`, `/robot1/scan`, `/robot1/cmd_vel`, and `/robot2/camera/image_raw`, `/robot2/scan`, `/robot2/cmd_vel`. That keeps everything cleanly separated while still letting a central fleet manager talk to both.

  * **Separate `ROS_DOMAIN_ID`s (best if they're completely independent):** Give Robot 1 `ROS_DOMAIN_ID=1` and Robot 2 `ROS_DOMAIN_ID=2`. They'll completely ignore each other's discovery and traffic on the shared Wi-Fi.

### Q14. Checking the Student's Statements

All four statements have some truth to them, but they're oversimplified or flat-out wrong:

1. **"Topics are always asynchronous."** → *Mostly true at the model level, oversimplified in practice.* Pub/sub itself is decoupled and asynchronous—publishers don't block waiting for subscribers. However, in real code, how callbacks run depends on your executor and threading setup; a slow callback in a single-threaded executor can effectively block other work, and ROS 2 even has synchronous-feeling patterns when everything runs in the same thread or uses `wait_for_message`-style wrappers.

2. **"Services are always synchronous."** → *Incorrect / outdated (especially in ROS 2).* Calling a service *conceptually* follows request/response, so people often call it synchronous. But in ROS 2 (`rclpy` / `rclcpp`), service calls are actually **asynchronous by default** using futures—you fire the request and handle the response when it comes back, without blocking the whole node. In fact, doing a blocking/synchronous service call inside a callback is a classic way to cause a deadlock.

3. **"TCP is always better than UDP."** → *Incorrect.* Neither is universally "better"; they optimize for different things. TCP is better when every byte must arrive intact and in order (config files, calibration parameters, non-real-time logs). UDP is better for high-rate, time-sensitive streams (live video, LiDAR, teleop/control loops) where stalling to retransmit a lost packet causes worse problems than just dropping it and moving on.

4. **"DDS is another transport protocol like TCP."** → *Incorrect.* DDS is a **middleware specification** (a publish/subscribe data-distribution layer), *not* a low-level transport protocol. It actually sits **above** transport protocols like UDP and TCP and uses them underneath—adding discovery, topic matching, serialization, and QoS policies on top.

### Q15. System Design Challenge — Autonomous Delivery Robot

#### 1. Required ROS Nodes

Splitting each hardware device and core job into its own node keeps things easy to debug and swap later:

* `camera_node` — drives the camera and publishes image frames.

* `lidar_node` — drives the LiDAR sensor and publishes laser/point-cloud scans.

* `imu_node` — reads accelerometer/gyroscope data from the IMU.

* `localization_node` — fuses IMU, LiDAR, and motor odometry to estimate the robot's pose.

* `navigation_node` — runs global/local path planning and obstacle avoidance, outputs velocity commands.

* `motor_controller_node` — takes velocity commands, talks to wheel motor drivers, and publishes wheel odometry.

* `battery_monitor_node` — tracks voltage, current, and state of charge; raises warnings if low.

* `estop_node` — handles software/hardware emergency stop state and safely overrides motion commands.

#### 2. Topics and Services

**Topics (continuous data streams):**

* `/camera/image_raw` — raw camera frames for perception/obstacle context.

* `/scan` — LiDAR scans for localization and obstacle avoidance.

* `/imu/data` — IMU orientation, angular velocity, and linear acceleration.

* `/odom` — wheel odometry calculated from motor encoders.

* `/pose` — fused robot pose estimate on the map.

* `/cmd_vel` — target linear/angular velocity commands for the robot.

* `/battery_state` — periodic battery percentage, voltage, and charging status.

* `/estop_state` — current emergency stop status (latched/published on change and heartbeat).

**Services (one-off requests/commands):**

* `/set_delivery_goal` — send a one-shot target destination (x, y, yaw) and get confirmation it was accepted (note: for real Nav2 setups with progress feedback/cancel, an Action would be even better, though a Service fits the basic prompt scope).

* `/get_battery_status` — query exact battery health/percentage on demand.

* `/trigger_estop` — force the robot into emergency stop state immediately and return confirmation.

* `/reset_estop` — clear the emergency stop only after it's safe to resume.

* `/reset_localization` — re-initialize the robot's pose if it gets lost.

#### 3. Publishers and Subscribers

| Node | Publishes To | Subscribes To | Services Provided | 
| ----- | ----- | ----- | ----- | 
| `camera_node` | `/camera/image_raw` | — | — | 
| `lidar_node` | `/scan` | — | — | 
| `imu_node` | `/imu/data` | — | — | 
| `localization_node` | `/pose` | `/scan`, `/imu/data`, `/odom` | `/reset_localization` | 
| `navigation_node` | `/cmd_vel` | `/pose`, `/scan`, `/camera/image_raw`, `/battery_state`, `/estop_state` | `/set_delivery_goal` | 
| `motor_controller_node` | `/odom` | `/cmd_vel`, `/estop_state` | — | 
| `battery_monitor_node` | `/battery_state` | — | `/get_battery_status` | 
| `estop_node` | `/estop_state` | — | `/trigger_estop`, `/reset_estop` | 

#### 4. Complete System Communication Diagram

```
flowchart LR
    CAM["camera_node"] -->|/camera/image_raw| NAV["navigation_node"]
    LID["lidar_node"] -->|/scan| LOC["localization_node"]
    LID -->|/scan| NAV
    IMU["imu_node"] -->|/imu/data| LOC
    MOT["motor_controller_node"] -->|/odom| LOC
    LOC -->|/pose| NAV
    BAT["battery_monitor_node"] -->|/battery_state| NAV
    EST["estop_node"] -->|/estop_state| NAV
    EST -->|/estop_state| MOT
    NAV -->|/cmd_vel| MOT


```

#### 5. Where Reliability Matters vs. Where Low Latency Matters

* **Low latency matters most (`Best Effort` / UDP-style):**

  * `/camera/image_raw`, `/scan`, and `/imu/data`: These arrive at high frequency (tens to hundreds of Hz). If a single scan or frame drops, the next one is already milliseconds away—stalling to retransmit old sensor data just slows down perception and localization.

  * `/cmd_vel`: You always want the *latest* velocity command executing right now, not a delayed old one. Paired with a short watchdog timeout on `motor_controller_node` (stop wheels if no fresh command arrives in, say, 200–500 ms), dropping an occasional packet is much safer than buffering stale motion commands.

* **Reliable delivery matters most (`Reliable` + `Transient Local` where useful):**

  * `/set_delivery_goal`, `/reset_localization`, `/get_battery_status`, `/trigger_estop`, and `/reset_estop`: These happen infrequently and *must* go through cleanly with acknowledgment. You can't afford to silently drop a delivery destination or a reset request.

  * `/estop_state`: This is the special case where you want **both** low latency and high reliability (plus `Transient Local` durability so any node that restarts immediately sees that the robot is stopped). And on a real delivery robot, software E-stop should always be backed up by a physical hardware relay/kill switch cutting motor power directly.

#### 6. Role of DDS in the Overall System

DDS is the communication backbone tying all eight nodes together without needing a single central master process:

* **Automatic discovery:** If the robot splits workloads across multiple compute units (say a Raspberry Pi for low-level motor/battery control and a Jetson for camera/LiDAR/navigation), DDS discovers all nodes across the internal Ethernet automatically.

* **Per-topic QoS tuning:** Unlike a one-size-fits-all TCP setup, DDS lets the robot run `Best Effort` QoS on heavy/fast streams (`/camera/image_raw`, `/scan`, `/imu/data`) and `Reliable` QoS on critical commands and states (`/estop_state`, `/set_delivery_goal`) at the exact same time.

* **Fault isolation:** Because nodes aren't tied to a single broker, if a non-critical node (like a camera logger or UI client) restarts or crashes, the rest of the robot keeps communicating cleanly.

* **Underlying transport flexibility:** DDS picks efficient transports automatically (UDP multicast for discovery and low-latency streams, shared memory when two nodes sit on the same computer to avoid copying big camera images over the network stack).