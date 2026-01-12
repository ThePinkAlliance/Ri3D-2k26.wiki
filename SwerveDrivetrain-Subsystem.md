# Overview

The Swerve Drivetrain subsystem has a couple of methods to control the speed and pitch of the collector. Which have command wrappers which have `Command` at the end of their names. For example, `setCollectorPitch` would be the method directly setting the motor speed with the REV Lib API. While the command wrapper would be named `setCollectorPitchCommand` which just wraps `setCollectorPitch` in a run once command for ease of use.

## Actions handled by Swerve Drivetrain
- Enabling and disabling the intake.
- Controlling the pitch angle of the collector.
- Plotting collector pitch and speed for debugging. 