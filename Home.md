# Welcome to the Ri3D-2k26 Documentation!

Grapefruit Explosion is not the best choice of name imo - Parker

## File Structure/Organization

- ***Main.java*** - Standard class found in FIRST FRC projects. First code execution. Calls the startRobot function located in *Robot.java*. Generally, this file is left unmodified and does not contain any of our own routines or variables.
- ***Robot.java*** - Standard class found in FIRST FRC projects. Contains methods that are called during different stages of the match/different stages commanded by the driver station. These can be used to call higher-level routines to operate the robot, however since CommandScheduler replaces this functionality, we are mostly only using this Class to set up telemetry and start/stop CommandScheduler.
- ***Constants.java*** - Our own Class. Contains global variables and centralizes our own configuration parameters to make them more easily editable. Currently contains the following objects:
  -  **Mode** states for REAL, SIM, or REPLAY.  
- ***RobotContainer.java*** - Our own Class. Configures CommandScheduler by binding commands from our subsystems to controller buttons and Command states. Here, we specify which Command states or controller buttons execute which commands of our subsystems. 
- ***Telemetry.java*** - Auto-Generated Class by CTRE. Contains NetworkTable commands to communicate data to the Driver Station for basic stats as well as the 2d representation of the robot. 
- **generated/** - Directory containing Classes with automatically-generated constants or settings using external tools Ex. from CTRE. Currently contains the following files:
  -  ***TunerConstants.java*** - Auto-Generated Class by CTRE. Contains the following parameters that configure the behavior of the motors and encoders: 
     -  PID Tuning Values
     -  Motor/Encoder IDs
     -  Inversions of Encoder values and Motor behavior
     -  Simulation values for inertia and friction voltage of motors
     -  Wheel dimensions and positions
     -  Motor/Controller/Encoder types/arrangements
     -  Theoretical free speed of motors
     -  Final drive ratios
     -  Objects to combine/organize the above parameters to pass to our commands
-  **subsystems/** - Directory containing Classes with commands for our individual subsystems. Currently contains the following files:
   -  ***CommandSwerveDrivetrain.java*** - Our own Class. Contains the commands that operate the swerve drivetrain. Methods will take in requests from CommandScheduler that are defined in *RobotContainer.java* and perform the appropriate action on the drivetrain using the configuration from *generated/TunerConstants.java* and *Constants.java*. Also contains basic routines to support simulation. 
