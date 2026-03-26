## What is WPILib?

- WPILib = The library/framework we use to program our robot in Java
- Built for FRC
- Contains useful classes and methods for interacting with many parts of the FRC control system
  - Handles: motors, sensors, joysticks, the driver station, etc.
- Uses a powerful command-based framework for handling behavior

Our job: use WPILib to design how the robot thinks and behaves

- E.g. organizing subsystems, defining commands, linking controls

## Goals For Today

- Understand how WPILib projects are structured
- Learn about how commands are defined and scheduled
- Make a small command to test it out

## WPILib Code Structure Overview

<img width="300" alt="image" src="https://github.com/user-attachments/assets/cd5cc293-8ab0-429f-aa36-da220a4b619a" />

## WPILib Program Flow Overview

<img width="869" alt="image" src="https://github.com/user-attachments/assets/a34fc33a-af95-4c0f-8a15-ac51e2e1fae8" />

- **Command Sources**: Responsible for starting commands
- **Commands**: Define robot behavior
- **Subsystems**: Responsible for the hardware, e.g. translating commands into motor output

## Command Sources: Triggers and Default Commands

* We bind Commands to Triggers (like button presses) in `configureBindings` in `RobotContainer`
* We can also set a default command for a Subsystem to run when idle

### Examples

Run intakeCommand when button 2 is pressed:
```java
joystick.button(2).onTrue(intake.intakeCommand());
```

Set arcadeDriveCommand to run by default:
```java
drive.setDefaultCommand(drive.arcadeDriveCommand(
    () -> driverController.getLeftY(),
    () -> driverController.getRightX()));
```

### Declaring a Command object

- means defining an action
- **DOES NOT RUN BY ITSELF**

Examples:

```java
Commands.run(() -> { ... })
Commands.runOnce(() -> { ... })
Commands.sequence(cmd1, cmd2, ...)
cmd1.andThen(cmd2)
new InstantCommand(() -> { ... })
subsystem.someCommandFactory()
```

### Scheduling a Command

- means telling WPILib to actually run it

Examples:

```java
button.onTrue(cmd)        // binding to a Trigger
subsystem.setDefaultCommand(cmd)
```

## Creating a Command Object: Example

```java
Commands.runOnce(() -> intake.retract(), intake)
```

- `Commands.runOnce(...)`: Creates a command that runs once, then ends immediately
- `() -> intake.retract()`: An anonymous function (lambda) that calls the `retract()` method on the `intake` subsystem
- `intake`: Specifies the subsystem this command requires (ensures only one command controls it at a time)

> This does **not** run the command. Pass it into something like `intake.setDefaultCommand()` to schedule.

## Commands and Method Chaining

- Complex commands can be built using **method chaining**
- Method chaining: calling methods on the return values of other methods
  (in this case, Command objects)
- You don’t need to memorize syntax now: just understand that complex behavior can be chained together.

Example:

```java
Commands.runOnce(() -> shooter.spinUp(), shooter) 
        .andThen(Commands.waitSeconds(2))
        .andThen(Commands.runOnce(() -> shooter.fire(), shooter));
```

What this Command does:

- Starts by spinning up the shooter wheels
- Waits 2 seconds for the wheels to reach speed
- Then fires once

It uses method chaining (specifically `.andThen()`) to run these actions one after the other.

## Command Factories

- Instead of creating commands inline everywhere, we often write **methods that return Command objects**
- These are called **command factories**
  - Keeps code organized and reusable
  - Placed inside the Subsystem class (if specific) or a class inside the `commands/` folder
- When placed inside a Subsystem class, use `this` as the required subsystem (it's a reference to the instance of the class)

Example (inside a `Climber` subsystem):

```java
public Command readyClimb() {
  return Commands.runOnce(
      // lambdas with more than one expression should be wrapped in curly braces {}
      () -> {
        if (climbIsReady()) climbState = ClimbState.PULL;
      },
      this);
}
```

Usage (in `RobotContainer`):

```java
driverController.a().onTrue(climber.readyClimb());
```

## Subsystems

- Represent robot parts like drivetrain, shooter, climber
- Own the hardware (motors, sensors)
  - Responsible for converting abstract Commands into real motor actions
- Expose methods that Commands use to control the robot
  - E.g. `elevator.goToPosition()`

> More details in the next lesson

## Code Structure Tour

Let’s trace through how **input** (button) turns into **output** (motor) in our wrist robot code.

See: the [971-robot-2025](https://github.com/frc971/971-robot-2025/tree/main) repo.

## Task for This Lesson

Follow the instructions [here](https://github.com/frc971/training-2025/tree/main/tasks/lesson2-indexer-task#lesson-2-intro-to-wpilib-indexer-task). A template project is provided for you in the same folder.

Important:
- Please test your solution to the task **in simulation** before submitting. See the [WPILib Simulator](https://github.com/frc971/training-2025/wiki/WPILib-Simulator) page for help.
- When you are ready to submit, **create a branch and pull request** on this repository with your solution.