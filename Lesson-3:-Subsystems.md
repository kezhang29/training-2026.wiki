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
## Real Code Examples
 
### Simple Angular Subsystem: `GroundPivot`
 
```java
public class GroundPivot extends AngularSubsystem {
    public GroundPivot() {
        super(getMotorConfig()); // MotorSubsystem auto-picks real or sim
    }
 
    public static MotorConfig getMotorConfig() {
        TalonFXConfiguration tc = new TalonFXConfiguration();
        tc.Slot0.kS = 0.33;
        tc.Slot0.kV = 5.0;
        tc.Slot0.kP = 8.0;
        tc.Slot0.kI = 30.0;
        tc.Slot0.GravityType = GravityTypeValue.Elevator_Static;
        tc.MotionMagic.MotionMagicCruiseVelocity = 0.5;
        tc.MotionMagic.MotionMagicAcceleration   = 10.0;
        tc.MotorOutput.NeutralMode = NeutralModeValue.Brake;
        tc.CurrentLimits.StatorCurrentLimit = 80.0;
        tc.Feedback.SensorToMechanismRatio = 36.0; // 36:1 gear reduction
 
        return MotorConfig.builder()
            .NAME("Ground Pivot")
            .ID(14)
            .BUS(new CANBus("Left Superstructure"))
            .LOG_UNIT(Degrees)
            .TALONFX_CONFIG(tc)
            .build();
    }
}
```

---

### Follower Motors + Behavior Override — `FlywheelLeft`
 
The flywheel has a lead and a follower motor. It also overrides `setVelocity()` to coast instead of holding zero RPM, since actively braking a spinning flywheel to zero is bad for the mechanism.
 
```java
public class FlywheelLeft extends AngularSubsystem {
    public FlywheelLeft() {
        super(getIO());
    }
 
    // Manually pick between real (with follower) and sim
    private static MotorIO getIO() {
        if (RobotBase.isReal()) {
            return new MotorWithFollowerTalonFX(
                getMotorConfig(), new MotorConfig[] { getFollowerConfig() });
        } else {
            return new MotorSim(getMotorConfig());
        }
    }
 
    public static MotorConfig getMotorConfig() { /* ... */ }
 
    // Follower config — copy lead, change ID and alignment
    public static MotorConfig getFollowerConfig() {
        return getMotorConfig().toBuilder()
            .NAME("Flywheel Left Follower")
            .ID(34)
            .FOLLOWER_ALIGNMENT(MotorAlignmentValue.Opposed) // spins opposite
            .build();
    }
 
    // Override: coast instead of commanding zero velocity
    @Override
    public void setVelocity(AngularVelocity goalVelocity) {
        if (goalVelocity.equals(RotationsPerSecond.zero())) {
            setCoast();
            this.goalVelocity = RotationsPerSecond.zero();
        } else {
            super.setVelocity(goalVelocity);
        }
    }
}
```

---
 
### Linear Mechanism with Angle Conversion: `Hood`
 
The hood uses a lead screw, so position is physically linear (inches) but we command it with an angle. The `Hood` base class overrides `setPosition(Angle)` to convert angle → lead screw distance using the law of cosines, then clamps to physical limits before calling `setPositionVoltage`.
 
```java
public abstract class Hood extends LinearSubsystem {
    public static final Distance UPPER_LIMIT = Inches.of(2.7);
    public static final Distance LOWER_LIMIT = Inches.of(0.0);
 
    @Override
    public void setPosition(Angle hoodAngle) {
        Distance goalDist = hoodAngleToLeadScrewInches(hoodAngle);
        Distance clamped = Meters.of(
            MathUtil.clamp(goalDist.in(Meters),
                LOWER_LIMIT.in(Meters), UPPER_LIMIT.in(Meters)));
        super.setPositionVoltage(clamped); // PositionVoltage (no motion profile)
    }
 
    // Converts a desired hood angle → lead screw extension (law of cosines)
    public static Distance hoodAngleToLeadScrewInches(Angle hoodAngle) { /* ... */ }
}
```

---


### Checklist for adding a new subsystem
 
1. Decide: angular or linear mechanism? → extend `AngularSubsystem` or `LinearSubsystem`
2. Build a `MotorConfig` with your CAN ID, bus, and `TalonFXConfiguration` (with PID gains and Motion Magic constraints)
3. Call `super(getMotorConfig())` in the constructor
4. If you need followers, use `MotorWithFollowerTalonFX` and build follower configs with `.toBuilder()`
5. Override any methods that need mechanism-specific behavior (e.g. clamp limits, coast on zero)
6. Test in simulation before running on real hardware

---


## Task for This Lesson

Follow the instructions [here](https://github.com/frc971/training-2025/tree/main/tasks/lesson3-shooter-task#lesson-3-subsystems-shooter-task). A template project is provided for you in the same folder.

Important:
- Please test your solution to the task **in simulation** before submitting. See the [WPILib Simulator](https://github.com/frc971/training-2025/wiki/WPILib-Simulator) page for help.
- When you are ready to submit, **create a branch and pull request** on this repository with your solution.