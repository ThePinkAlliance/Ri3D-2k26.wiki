# Welcome to the Ri3D-2k26 Documentation!

Grapefruit Explosion is not the best choice of name imo - Parker

## File Structure/Organization

- ***Main.java*** - Standard class found in FIRST FRC projects. First code execution. Calls the startRobot function located in *Robot.java*. Generally, this file is left unmodified and does not contain any of our own routines or variables.
- ***Robot.java*** - Standard class found in FIRST FRC projects. Contains methods that are called during different stages of the match/different stages commanded by the driver station. These can be used to call higher-level routines to operate the robot, however since CommandScheduler replaces this functionality, we are mostly only using this Class to set up telemetry and start/stop CommandScheduler.
- ***Constants.java*** - Our own Class. Contains global variables and centralizes our own configuration parameters to make them more easily editable. Currently contains the following objects:
  -  `Mode` states for REAL, SIM, or REPLAY.  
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
-  **subsystems/** - Directory containing Classes with commands for our individual subsystems. For more details on our individual subsystems, please see pages [[SwerveDrivetrain Subsystem]], [[Shooter Subsystem]], and [[Collector Subsystem]]. Currently contains the following files:
   -  ***CommandSwerveDrivetrain.java*** - Our own Class. Contains the commands that operate the swerve drivetrain. Methods will take in requests from CommandScheduler that are defined in *RobotContainer.java* and perform the appropriate action on the drivetrain using the configuration from *generated/TunerConstants.java* and *Constants.java*. Also contains basic routines to support simulation. 

## CommandScheduler and Command-Based Programming

The Command Scheduler is a Class provided by FIRST WPILib that allows us to use Command-Based Programming to manage routines in our software. To use it, we define routines for our subsystems (called commands) and bind them to listeners for events such as robot states (teleop/auto) or joystick input. CommandScheduler will execute those commands for us based on which listener they are assigned to without writing conditionals and if-statements ourselves. This solution helps manage conflicts from multiple commands being given to a single piece of hardware from multiple places within our code, as it takes an object-oriented approach to linking our inputs and states with out our hardware commands and outputs. This results in significant changes to our code compared to more conventional approaches, as we do not rely on conditionals and if-statements to perform actions on our robot, nor do we use most of the methods provided for us in *Robot.java*.

Each of our subsystems have several commands associated with them. For example, "Drive Robot" would be a command for a drivetrain that moves the robot in relation to joystick position. Each command has an initialize step that runs once, then an execute step that will run repeatedly until `ifFinished` is set true by the selected condition, then an end step that runs once. This chain of command execution can be started a number of ways depending on how many times and when you want it to execute. `runOnce()` for example, will only run the execute step once. You can also create command groups for commands you want to run in parallel or in a specific order. As for when to execute, you can use the built in triggers for joystick axises such as `joystick.a()` or `joystick.back()`. CommandScheduler also receives robot states for Autonomous and Teleoperated modes, so specific actions can be performed depending on the state commanded by the Driver Station or Field Management System. 

For full documentation on all supported features, visit https://docs.wpilib.org/en/stable/docs/software/commandbased/command-scheduler.html. Or see the pages for each individual subsystem for a more detailed overview. 