# ubot — An Autonomous Indoor Navigation Robot Built From First Principles

**ROS 2 Jazzy · Nav2 · SLAM Toolbox · ros2_control · C++ · Python · ESP32 · Gazebo**

ubot is a four-wheel differential-drive mobile robot I designed and built as a low-cost autonomous navigation research platform. It maps real indoor environments with 2D LiDAR SLAM, navigates to goals autonomously with the Nav2 stack, and runs closed-loop motor control across a custom serial bridge between a Raspberry Pi and an ESP32 — with a matching Gazebo simulation for development away from the hardware.

<figure markdown>
  ![The assembled ubot robot](../assets/ubot/real_robot.jpg){ width="480" }
  <figcaption>The assembled robot at the Unilag Design Studio — LD19 LiDAR on top, camera housing at the front</figcaption>
</figure>

---

## Why I built it

Commercial research platforms like the TurtleBot 4 cost more than most university lab budgets in Nigeria allow, and their integrated electronics hide exactly the layers a robotics student most needs to understand: how a velocity command becomes wheel motion, how encoder ticks become a pose estimate, and how a navigation stack consumes both.

I wanted a platform where **every layer of the autonomy stack is mine to inspect and modify** — from the H-bridge PWM signals on the bench up to the behaviour tree deciding when to replan — built from parts that are cheap and locally available: an ESP32 dev board, BTS7960 motor drivers, hobby DC gear motors with quadrature encoders, a Raspberry Pi, and a ~$90 LDRobot LD19 LiDAR.

---

## What I built

The system is a full vertical slice of a modern ROS 2 mobile robot:

```mermaid
graph TD
    subgraph "Navigation (Raspberry Pi)"
        NAV["Nav2 Stack<br/>bt_navigator · DWB · A* planner"]
        SLAM["SLAM Toolbox<br/>online async + loop closure"]
    end

    subgraph "Perception"
        LD19["LDRobot LD19 LiDAR<br/>/scan"]
    end

    subgraph "Control (Raspberry Pi)"
        DDC["diff_drive_controller<br/>(ros2_control, 30 Hz)"]
        HW["UbotHardware<br/>custom hardware_interface plugin (C++)"]
    end

    subgraph "Embedded (ESP32)"
        FW["Ros-esp32_bridge firmware<br/>30 Hz PID per wheel"]
        MTR["2× BTS7960 H-bridges<br/>4× DC gear motors"]
        ENC["Quadrature encoders<br/>3956 CPR"]
    end

    NAV -->|/cmd_vel| DDC
    LD19 -->|/scan| SLAM
    LD19 -->|/scan| NAV
    SLAM -->|map → odom TF| NAV
    DDC <--> HW
    HW <-->|"serial text protocol<br/>'m L R' / 'e' @ 115200"| FW
    FW --> MTR
    ENC --> FW
```

| Property | Value |
|---|---|
| Platform | 4WD differential drive, front-wheel encoders |
| Compute | Raspberry Pi (ROS 2 host) + ESP32 NodeMCU (motor controller) |
| Chassis | 0.41 × 0.237 × 0.203 m, ~3.0 kg |
| Drive | 4× DC gear motors, dual BTS7960 H-bridges, 30 Hz PID on ESP32 |
| Odometry | 3956 CPR quadrature encoders, 0.033 m wheels, 0.264 m track |
| LiDAR | LDRobot LD19, 360° 2D scans on `/scan` |
| IMU | Bosch BNO055 (driver + EKF fusion configured, integration in progress) |
| Software | ROS 2 Jazzy, ros2_control, Nav2, SLAM Toolbox, Gazebo (gz-sim) |

The workspace is organised as four first-party packages — `ubot_description` (URDF/xacro model), `ubot_control` (the C++ hardware interface), `ubot_bringup` (launch files and tuned configs), and `ubot_debugger` (PID telemetry tooling) — plus vendored sensor drivers and the ESP32 firmware.

<div class="grid" markdown>

<figure markdown>
  ![ubot drive train system diagram](../assets/ubot/drive_train.jpg){ width="380" }
  <figcaption>Drive train system: an ESP32 (WROOM-32S) drives dual BTS7960 H-bridges and 4× JGB-520 geared motors, with encoder feedback on the 3.3 V rail</figcaption>
</figure>

<figure markdown>
  ![Drive train power supply diagram](../assets/ubot/drive_train_power.jpg){ width="380" }
  <figcaption>Drive train power: 4S 18650 Li-ion pack (9900 mAh) through a 10 A BMS and buck conversion to 13 V</figcaption>
</figure>

<figure markdown>
  ![Universal power supply diagram](../assets/ubot/power_supply.jpg){ width="380" }
  <figcaption>Universal power input: 15 V DC split to the Pi's UPS HAT and the drive supply</figcaption>
</figure>

</div>

---

## Engineering highlights

### A custom ros2_control hardware interface over a plain-text serial protocol

Rather than running ROS on the microcontroller, I split responsibilities cleanly: the ESP32 firmware speaks a minimal text-command protocol — `e` to read encoder counts, `m <L> <R>` to set per-wheel velocity targets in ticks-per-frame, `q` to dump PID state — and a custom C++ `hardware_interface::SystemInterface` plugin, `UbotHardware`, bridges that protocol into ros2_control's `read()`/`write()` lifecycle via libserial at 115200 baud.

This means the *standard* `diff_drive_controller` does all the kinematics — the robot benefits from a battle-tested upstream controller while the hardware-specific code stays under 500 lines. A `/cmd_vel` Twist flows: Nav2 → `diff_drive_controller` → `UbotHardware::write()` → serial → ESP32 PID → PWM, and encoder ticks flow back the same path into `/odom` and TF.

I actually evaluated two firmware architectures for this — a micro-ROS node subscribing to `/cmd_vel` directly on the ESP32, versus the dumb-bridge + ros2_control approach — and chose the bridge: it keeps all tunable logic on the Pi where iteration is fast, survives Wi-Fi/agent dropouts (10-second watchdog auto-stop on the firmware side), and composes with the rest of the ros2_control ecosystem (`joint_state_broadcaster`, controller chaining) for free.

### Embedded closed-loop speed control

Each wheel runs a 30 Hz PID loop on the ESP32 with interrupt-driven quadrature decoding, a low-pass IIR filter on measured RPM, integral anti-windup clamping, and a dead-zone feedforward offset that jumps the H-bridge past its ~50-PWM static-friction dead band. Diagnostics stream continuously over a second serial port, and a small Python node (`ubot_debugger`) republishes 14 PID signals as ROS topics for live PlotJuggler inspection during tuning.

### Deliberate odometry trade-offs

The chassis drives all four wheels but only the front pair carries encoders — a wiring-simplicity trade-off I made consciously and documented. `diff_drive_controller` is configured for the encoded pair, with the rear joints published as state-only mirrors so the URDF and TF tree stay honest. Wheel radius and track width are kept synchronised across the three places they appear (firmware, URDF, controller YAML), with a written calibration procedure (drive 1 m, spin 360°) based on Borenstein & Feng's systematic-odometry-error method.

### Simulation parity

The same URDF drives a Gazebo (gz-sim) simulation through `gz_ros2_control`, with parallel parameter files (`sim_nav2_params.yaml`, `sim_ubot_controllers.yaml`) mirroring the real-robot configs — so Nav2 behaviour changes can be validated in simulation before touching hardware.

---

## Results

The robot has mapped and navigated **five distinct real indoor environments** — three studio spaces, a T-shaped corridor, and the project defence venue — with SLAM Toolbox pose-graph serialisations saved for map reuse and re-localisation.

<div class="grid" markdown>

<figure markdown>
  ![SLAM map — studio 3](../assets/ubot/map_studio_3.png)
  <figcaption>Studio 3 — occupancy grid from SLAM Toolbox</figcaption>
</figure>

<figure markdown>
  ![SLAM map — T-shaped corridor](../assets/ubot/map_tee_map.png)
  <figcaption>T-shaped corridor</figcaption>
</figure>

<figure markdown>
  ![SLAM map — defence venue](../assets/ubot/map_defence_map.png)
  <figcaption>Project defence venue</figcaption>
</figure>

<figure markdown>
  ![SLAM map — studio 1](../assets/ubot/map_studio_1.png)
  <figcaption>Studio 1</figcaption>
</figure>

</div>

Nav2 tuning was done empirically on hardware, and the parameter files carry the changelog inline: fixing a mis-scaled `BaseObstacle` critic that let the robot brush obstacles, correcting the inflation radius to the robot's true footprint, switching the global planner to A*, and moving the velocity smoother to closed-loop mode so smoothing acts on measured rather than commanded velocity.

The full system runs live as: bringup (ros2_control + LiDAR) → SLAM Toolbox → Nav2 → goals from RViz.

---

## Documentation as a deliverable

I treated documentation as part of the engineering. The workspace ships with a **55-page MkDocs Material site** generated from an exhaustive source read: architecture and data-flow walkthroughs, a page per package, every topic/parameter/frame catalogued, hardware and firmware references, operational guides (bringup, calibration, tuning, troubleshooting), and an honest known-issues register with severity ratings and proposed fixes.

That issues register is worth highlighting: it documents what *doesn't* work yet — IMU/EKF fusion configured but not yet enabled, PID gains flagged as untuned starting values, a serial-port race between the diagnostics node and the hardware interface — because knowing a system's limits precisely is what makes it a usable research platform.

---

## Lessons learned

- **Serial ports are a shared resource with no referee.** Two processes can open the same `/dev/ttyUSB` device on Linux and silently split each other's bytes. My diagnostics node and hardware interface raced exactly this way; the fix was a dedicated second serial stream for telemetry.
- **Parameters lie unless flags say otherwise.** `diff_drive_controller` velocity limits can be silently ignored without the matching `has_*_limits` booleans — a reminder to verify config against the *installed* version's semantics, not the docs for latest.
- **Keep one source of truth for physical constants.** Wheel radius and track width live in the firmware, the URDF, and the controller config. A mismatch anywhere corrupts odometry invisibly; I now treat those three as a synchronised set with a checklist.
- **Simulation earns its setup cost.** Nav2 costmap and critic tuning involves many iterations; doing the coarse passes in Gazebo saved hours of battery swaps and physical resets.
- **Write down what's broken.** The known-issues register turned vague "it drifts sometimes" feelings into concrete, prioritised engineering tickets.

---

## Roadmap

- Enable the already-configured BNO055 + `robot_localization` EKF fusion and quantify heading-drift improvement against wheel-only odometry.
- Empirical PID re-tune on hardware using the PlotJuggler telemetry pipeline.
- Bring up the RGB-D camera (already modelled in URDF and simulated in Gazebo) on the real robot for visual perception work.
- Odometry benchmarking across surface types (tile vs. carpet) using the five saved maps as ground-truth environments.

---

!!! info "Code & documentation"
    The workspace (four ROS 2 packages, ESP32 firmware, full documentation site, and an accompanying manuscript) is not yet published on GitHub — available on request at [praiseorji4@gmail.com](mailto:praiseorji4@gmail.com).
