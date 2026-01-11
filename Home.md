# Welcome to the Ri3D-2k26 Documentation!

Grapefruit Explosion is not the best choice of name imo - Parker

## File Structure/Organization

- ***Main.java*** - Standard class found in FIRST FRC projects. First code execution. Calls the startRobot function located in *Robot.java*. Generally, this file is left unmodified and does not contain any of our own routines or variables.
- ***Robot.java*** - Standard class found in FIRST FRC projects. Contains methods that are called during different stages of the match/different stages commanded by the driver station. These can be used to call higher-level routines to operate the robot, however since CommandScheduler replaces this functionality, we are mostly only using this Class to set up telemetry and start/stop CommandScheduler.
- ***RobotContainer.java*** - Our own Class. Configures CommandScheduler by binding commands from our subsystems to controller buttons and Command states. Here, we specify which Command states or controller buttons execute which commands of our subsystems. 
- ***Telemetry.java*** - Auto-Generated Class by CTRE. Contains NetworkTable commands to communicate data to the Driver Station for basic stats as well as the 2d representation of the robot. 
- **generated/** - Directory containing Classes with automatically-generated constants or settings using external tools Ex. from CTRE.
  -  
