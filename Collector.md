# Overview
The collector subsystem has a couple of methods to control the speed and pitch of the collector. Which have command wrappers which have `Command` at the end of their names. For example, `setCollectorPitch` would be the method directly setting the motor speed with the REV Lib API. While the command wrapper would be named `setCollectorPitchCommand` which just wraps `setCollectorPitch` in a run once command for ease of use.

## Collecting Balls
Command Flow for collecting:
- Collector activation on button activation.