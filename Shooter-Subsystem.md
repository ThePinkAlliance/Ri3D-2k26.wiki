# Overview

The shooter subsystem is shared between shooter commands that use it to change flywheel velocity. Like `Shooter.setShooterVelocityCommand` command which takes a velocity as an argument and sets the motor velocity. Keep in mind that the motor will maintain speed until its otherwise commanded to stop. This command is meant to be one command out of an entire command chain for shooting.  