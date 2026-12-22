# Encoder study for wheel odometry (flagship, planned)

> **Result in one line:** _TBD after experiments. Target form: "Encoder type changed odometry drift by X%/m; wheel slip contributed Y%/m; returns diminish above Z counts/rev"_

| | |
|---|---|
| **Role** | Solo: test design, electronics, ROS 2 software, data analysis. CAD: _TBD (design the encoder test module myself vs. use a kit chassis; still open)_ |
| **When** | 2027 → 2028 (see [roadmap](../../docs/roadmap.md)) |
| **Platform** | Differential-drive mobile robot, ROS 2, Python |
| **Links** | code: _TBD repo_ · CAD: _TBD_ · dataset: _TBD_ · video: _TBD_ |

## Research question
How much do encoder **type**, **resolution** and **placement** matter for wheel-odometry drift, compared with wheel **slip**? Where do the returns diminish?

This is a measurement study first and a robot second, which plays to the same skills as my measurement automation work: a controlled setup, repeatable runs, and honest error bars.

## Variables
**Encoder types**
| Type | Example class | Expected strength | Expected weakness |
|---|---|---|---|
| Incremental optical | quadrature disc + photointerrupter | high resolution, low noise | dust, alignment |
| Magnetic Hall (incremental) | motor-mounted Hall encoder | cheap, robust | low resolution |
| Magnetic absolute | AS5600 / AS5047-style | absolute angle, no missed counts | nonlinearity, magnet alignment |
| Capacitive | AMT10x-style | configurable resolution, robust | _TBD_ |

**Placement:** motor shaft (before gearbox) vs. wheel shaft (after gearbox). Gearbox backlash shows up only on the motor-side reading.

**Held constant (for this study):** differential drive, same motors, same wheels. Drivetrain and motor comparisons are later studies.

## Method
- Mount several encoders on the **same wheel in the same run**, so every encoder sees identical motion and slip. Log them all with synchronized timestamps.
- **Ground truth:** LiDAR scan matching plus AprilTags or a ceiling camera.
- Repeat on standard paths (straight line, square, figure-eight) and on at least two floor surfaces to vary slip.

## Metrics
| Metric | Unit | Notes |
|---|---|---|
| Position drift per meter traveled | % or mm/m | vs. ground truth |
| Heading error per turn | deg/turn | most sensitive to wheel-base error and slip |
| Velocity noise | std of speed estimate | at fixed commanded speed |
| Speed-control quality | rise time, overshoot, steady-state ripple | same PID, swap the feedback encoder |
| Slip contribution | % of total drift | ground truth vs. encoder-predicted path |

**Optional fusion result:** cheap encoder + cheap IMU vs. high-end encoder alone. Can sensor fusion beat buying a better encoder?

## System overview
_TBD: block diagram. Encoders → MCU (timestamped capture) → ROS 2 nodes → rosbag → Python analysis. Ground truth from LiDAR/camera on a separate synchronized stream._

## Key decisions
1. **Study instead of a generic robot.** A focused, measurable question makes a stronger portfolio piece and a clearer statement of purpose than "I built a robot."
2. **Differential drive.** It has the simplest kinematics, so encoder effects aren't hidden by drivetrain complexity.
3. **All encoders on one wheel at once.** This removes run-to-run variation from the comparison.
4. _TBD: CAD ownership, MCU choice, ground-truth choice (record as decision records)._

## Results
| Encoder | Placement | Drift (%/m) | Heading err (deg/turn) | Velocity noise | Cost |
|---|---|---|---|---|---|
| _TBD_ | | | | | |

## Failures & lessons
_TBD_

## What I'd do differently
_TBD_

## Later studies (out of scope here)
- Drivetrain comparison (diff drive vs. skid steer vs. mecanum)
- Motor comparison (brushed vs. BLDC, gear ratio)
