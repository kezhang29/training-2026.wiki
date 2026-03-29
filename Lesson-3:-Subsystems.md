## What are Subsystems?

Think of each subsystem as a _self-contained box_ that manages a specific robot mechanism.

- Keeps code organized by robot functions (e.g. drivetrain, intake)
- Improve readability
- Makes testing easier

Some examples of subsystems are:

<img width="400" height="300" alt="Screenshot 2026-03-27 at 3 02 24 PM" src="https://github.com/user-attachments/assets/23bd8ce4-e4ee-47e2-b9ae-0a06c978f285" />
<img width="400" height="300" alt="Screenshot 2026-03-27 at 3 04 42 PM" src="https://github.com/user-attachments/assets/10e3f43c-f36f-42fd-95eb-2a045ccbc060" />
<img width="400" height="300" alt="Screenshot 2026-03-27 at 3 11 18 PM" src="https://github.com/user-attachments/assets/6eaa6c8a-05f4-4f96-b76a-b62b48510b36" />
<img width="400" height="300" alt="Screenshot 2026-03-27 at 3 15 59 PM" src="https://github.com/user-attachments/assets/b92e3fde-7da5-40b7-9cb2-fc6c01a1605b" />

## PID Control and Tuning

Many mechanisms (like a hood or turret) need to move precisely to a target position or speed. A PID controller adjusts motor output based on the difference between the current state and the goal, called **error**.

### PID Terms
 
| Term | Constant | What It Does |
|---|---|---|
| **Proportional** | `kP` | Bigger error corresponds to bigger correction. |
| **Integral** | `kI` | Fixes small long-term errors that P alone can't resolve (e.g. friction). |
| **Derivative** | `kD` | Reacts to how fast error is changing and smooths motion and reduces overshoot. |
 
We also use **feedforward** terms to compensate for known forces:
 
| Term | Constant | What It Does |
|---|---|---|
| **Static friction** | `kS` | Minimum voltage to overcome static friction |
| **Velocity** | `kV` | Voltage needed to hold a given velocity |
| **Acceleration** | `kA` | Voltage needed to accelerate |
| **Gravity** | `kG` | Voltage needed to hold against gravity |

### Why Tune PID?

- If the values are too low: system may be too slow or never reach the goal
- If too high: system may overshoot or oscillate wildly

Read [Lesson 5](https://github.com/kezhang29/training-2026/wiki/Lesson-5:-Control-Systems-(Extra)) for more information.

## CTRE Talon FX Motor

![Kraken_X60_brushless_motor_powered_by_Talon_FX_1](https://github.com/user-attachments/assets/beed08d6-fbe1-4828-82d2-b5fcb07cd67c)

- Smart motor controller with integrated encoder (can translate mechanical motion into code representing an angle, position, speed, etc)
- Supports advanced features:

  - Built-in PID controls
  - Motion profiling
  - Current limiting

### Key Talon FX Features

- Tells the motor to spin forward/backward at x percent power (Motor output power is in between -1.0 to 1.0): `.Set(ControlMode::PercentOutput, value)`
- Returns motor's encoder position: `.GetSelectedSensorPosition()`
- Tunes motor's built-in PID controllers: `.Config_kP(...)`, `.Config_kI(...)`, `.Config_kD(...)`, `.Config_kF(...)`
- `.SetNeutralMode(Brake/Coast)`

### Motion Magic

A control mode in CTRE TalonFX motor controllers that:

- Moves a mechanism to a target position
- Controls velocity and acceleration
- Has built-in control so it is not needed to manually write PID loops

## Architecture Overview
 
Instead of each subsystem having its own `IO` interface and `IOTalonFX` / `IOSim` classes, we use a **shared, motor abstraction**. One set of hardware classes handles all mechanisms.
 
```
FlywheelLeft / HoodLeft / TurretRight / GroundPivot / ...
        │
        │  extends
        ▼
AngularSubsystem  or  LinearSubsystem
        │
        │  extends
        ▼
    MotorSubsystem
        │
        │  uses
        ▼
    MotorIO  (abstract)
       / \
      /   \
     ▼     ▼
MotorTalonFX    MotorSim
(real robot)    (simulation)
```
 
`MotorSubsystem` automatically picks the right implementation at startup so **no manual swapping in `RobotContainer`**.

## Class Reference
 
### `MotorIO` (Abstract)
 
**`lib/superstructure/MotorIO.java`**
 
The shared contract between the high-level subsystem logic and the actual hardware (or simulation). Every motor backend must implement it.
 
It holds the current state as fields that implementations update during `periodic()`:
 
```java
public abstract class MotorIO {
    // State — written by implementations, read by MotorSubsystem
    protected Angle position = Rotations.of(0.0);
    protected AngularVelocity velocity = RotationsPerSecond.of(0.0);
    protected Voltage appliedVoltage;
    protected Current supplyCurrent;
    protected Current statorCurrent;
    protected Temperature temperature;
    protected boolean connected = false;
 
    // Abstract methods every implementation must provide
    public abstract void setVoltage(Voltage goalVoltage);
    public abstract void setVelocity(AngularVelocity goalVelocity);
    public abstract void setPosition(Angle goalPosition);
    public abstract void setPosition(Distance goalPosition);   // for elevators
    public abstract void setPositionVoltage(Angle goalPosition);
    public abstract void setCoast();
    public abstract void resetPosition(Angle newPosition);
    public abstract void resetPosition(Distance newPosition);
}
```
### `MotorConfig`
 
**`lib/superstructure/MotorConfig.java`**
 
A Lombok `@Builder` record that bundles everything needed to set up a motor. You build one per motor (and one per follower) inside the subsystem's static factory method.
 
```java
MotorConfig config = MotorConfig.builder()
    .NAME("Ground Pivot")           // used for logging key prefix
    .ID(14)                         // CAN ID
    .BUS(new CANBus("Left Superstructure"))
    .TALONFX_CONFIG(tc)             // TalonFXConfiguration with PID gains
    .LOG_UNIT(Degrees)              // optional — Rotations by default
    .FOC(true)                      // optional — true by default
    .build();
```
 
For followers, use `.toBuilder()` to copy the lead config and change only what differs:
 
```java
MotorConfig follower = getMotorConfig().toBuilder()
    .NAME("Flywheel Left Follower")
    .ID(34)
    .FOLLOWER_ALIGNMENT(MotorAlignmentValue.Opposed) // spins opposite direction
    .build();
```
---
 
### `MotorTalonFX`
 
**`lib/superstructure/MotorTalonFX.java`**
 
The **real hardware implementation** of `MotorIO`. Runs on the actual robot.
 
What it does:
- Creates the `TalonFX` object and applies the config from `MotorConfig`
- Registers Phoenix 6 status signals (`positionSignal`, `velocitySignal`, etc.) at **100 Hz**
- Refreshes all signals each `periodic()` and writes values into the parent `MotorIO` fields
- Sends control requests (`VoltageOut`, `VelocityVoltage`, `DynamicMotionMagicVoltage`, etc.) when commanded
 
```java
// Inside MotorTalonFX.periodic():
BaseStatusSignal.refreshAll(
    positionSignal, velocitySignal, appliedVoltageSignal, ...);
 
position  = positionSignal.getValue();
velocity  = velocitySignal.getValue();
connected = BaseStatusSignal.isAllGood(positionSignal, velocitySignal, appliedVoltageSignal);
```
 
**With a CANcoder:** Pass an `Optional<CANcoderConfig>` to the constructor. The TalonFX is automatically set up for `RemoteCANcoder` position fusion and the absolute position is logged separately.
 
---
 
### `MotorWithFollowerTalonFX`
 
**`lib/superstructure/MotorWithFollowerTalonFX.java`**
 
Extends `MotorTalonFX` to add one or more follower motors. Followers are locked via CTRE's `Follower` control request (they mirror the lead automatically) and have their signals logged separately.
 
```java
new MotorWithFollowerTalonFX(leadConfig, new MotorConfig[] { followerConfig })
```
 
You only ever command the lead motor — the follower tracks it automatically.
 
---
 
### `MotorSim`
 
**`lib/superstructure/MotorSim.java`**
 
The **simulation implementation** of `MotorIO`. Uses WPILib's `TrapezoidProfile` to simulate movement toward a goal without any real hardware.
 
```java
// Reads MotionMagic constraints from the same MotorConfig — keep them reasonable!
profile = new TrapezoidProfile(
    new TrapezoidProfile.Constraints(
        config.TALONFX_CONFIG().MotionMagic.MotionMagicCruiseVelocity,
        config.TALONFX_CONFIG().MotionMagic.MotionMagicAcceleration));
```
 
> `MotorSim` uses the **same `MotorConfig`** as the real motor, so your Motion Magic constraints affect sim behavior. If `CruiseVelocity` and `Acceleration` are `0`, the mechanism won't move in sim.
 
---
 
### `MotorSubsystem`
 
**`lib/superstructure/MotorSubsystem.java`**
 
The glue layer between high-level commands and the `MotorIO` backend. It stores the **desired goal** and dispatches the right call to IO each cycle.
 
#### Control Modes
 
```java
protected enum Mode {
    VOLTAGE,          // direct voltage output
    VELOCITY,         // velocity PID
    POSITION,         // Motion Magic position
    POSITION_VOLTAGE, // PositionVoltage request (no profile)
    COAST,            // coast mode
    NONE              // do nothing (initial state)
}
```
 
When you call `setPosition(angle)`, it sets `controlMode = Mode.POSITION` and stores `goalPosition`. On the next `periodic()`, it calls `io.setPosition(goalPosition)`. **Commands just set goals — IO executes them every loop cycle.**
 
#### Automatic Sim / Real Selection
 
```java
public MotorSubsystem(MotorConfig motorConfig) {
    this(RobotBase.isSimulation()
        ? new MotorSim(motorConfig)
        : new MotorTalonFX(motorConfig));
}
```
 
> You don't switch IO implementations in `RobotContainer`. `MotorSubsystem` picks real or sim automatically at startup.
 
---
 
### `AngularSubsystem` & `LinearSubsystem`
 
**`lib/superstructure/AngularSubsystem.java`** · **`lib/superstructure/LinearSubsystem.java`**
 
Thin intermediary classes — your actual subsystem extends one of these, not `MotorSubsystem` directly.
 
| Class | Use For | Extra Methods |
|---|---|---|
| `AngularSubsystem` | Rotational mechanisms: flywheels, turrets, pivots | None — semantic distinction only |
| `LinearSubsystem` | Linear mechanisms: hood lead screw, elevators | `getLinearPosition()`, `getLinearVelocity()` |
 
`LinearSubsystem` adds helpers that convert rotations → meters based on your gear ratio:
 
```java
public Distance getLinearPosition() {
    return Meters.of(getPosition().in(Rotations));
}
```


### File 1 - `Wrist.java`

**aka the main logic of the subsystem**

- Receives sensor data from `WristIO`
- Tells `WristIO` what motor outputs to apply
- Holds PID loops, state machines, etc.

> Think of it as the "brain of the wrist"

### File 2 - `WristIO.java`

**aka the Java interface file**

- Defines the contract between the logic and the hardware
- Includes methods like `updateInputs()`, `setVoltage()`, etc. that must be provided by the real/sim classes.

```java
public interface WristIO {
    public void updateInputs(WristIOInputs inputs);
    public void setVoltage(double volts);
}
```

- It ensures that implementations like `WristIOTalonFX` or `WristIOSim` will work when using `Wrist.java`

> No matter the type of implementation, follow this interface

### WristIO Inputs

- A data-holding class in `WristIO.java` that represents the current state of the hardware
- Used to pass data like sensor readings and status info from the IO implementation (e.g. `WristIOTalonFX`) to the main subsystem logic (`Wrist.java`)

#### Where It Is Set

- Inside `WristIOTalonFX` or `WristIOSim`, for example:

```java
@Override
public void updateInputs(WristIOInputs inputs) {
    inputs.position = Radians.of(sim.getAngleRads());
    inputs.velocity = RadiansPerSecond.of(sim.getVelocityRadPerSec());
    inputs.appliedVoltage = appliedVoltage;
    inputs.supplyCurrent = Amps.of(Math.abs(sim.getCurrentDrawAmps()));
    // Add more
}
```

> Raw sensor data is being used to populate the fields in the `inputs` object

#### How It Is Passed Around

- In `Wrist.java`, declared and updated like this:

```java
public class Wrist extends SubsystemBase {
  private final WristIO io;
  private final WristIOInputs inputs = new WristIOInputs();
}

@Override
public void periodic() {
    io.updateInputs(inputs);
    // Use the input data for logic after
}
```

#### Syntax Example

**Aka a set of rules that defines how the code must be written so that the computer understands it**

```java
public static class WristIOInputs {
  public Angle position = Radians.zero();
  public AngularVelocity velocity = RadiansPerSecond.zero();
  public Voltage appliedVoltage = Volts.zero();
  public Current supplyCurrent = Amps.zero();
  public Current statorCurrent = Amps.zero();
  public Temperature temperature = Celsius.zero();
  public boolean connected = false;
}
```

### File 3 - `WristIOTalonFX.java`

**aka real hardware implementation**

- Implements `WristIO` using a TalonFX motor
- Talks to real motor controllers
- Updates sensor readings and sends voltage outputs

> Plug in this file for real-world operation

### File 4 - `WristIOSim.java`

**aka simulation implementation**

- Mocks sensor values and simulates movement
- Lets you run and test `Wrist.java` without a robot
- Implements `WristIO` using WPILib's sim features

> Swap this in when testing in the simulation

### How They Work Together

```
Wrist.java

  ↕ (uses)

WristIO (interface)

  ↕ (implemented by)

WristIOTalonFX.java   ← for real robot
WristIOSim.java       ← for sim/testing
```

> Choose which implementation to use based on which real/sim build mode you want to run

#### How to "Plug In" The Implementation

- Inside `RobotContainer`, create your subsystem like this:

```java
// For real robot
Wrist wrist = new Wrist(new WristIOTalonFX());

// For sim
Wrist wrist = new Wrist(new WristIOSim());
```

### When to Use This Pattern

- If the subsystem uses motors/sensors
- Systems that want to be simulated
- Subsystems that's hardware might change later


## Task for This Lesson

Follow the instructions [here](https://github.com/frc971/training-2025/tree/main/tasks/lesson3-shooter-task#lesson-3-subsystems-shooter-task). A template project is provided for you in the same folder.

Important:
- Please test your solution to the task **in simulation** before submitting. See the [WPILib Simulator](https://github.com/frc971/training-2025/wiki/WPILib-Simulator) page for help.
- When you are ready to submit, **create a branch and pull request** on this repository with your solution.