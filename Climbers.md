# Overview
The climbers are broken into two distinct types the ratcheting climbers and the extending climbers. The ratcheting climbers are responsible for pulling the robot up the truss. The extending climbers are responsible for grabbing the truss and pulling the robot up until the ratcheting climbers physically lock onto the truss.

## Climbing Process
```mermaid
flowchart TD
    A(Arrive at Hub) -->|Extend the Middle Climber to L1| B(Lock on to L1 with Hold Climbers)
    B --> |Extend the Middle Climber to L2| C(Lock on to L2 with Hold Climbers)
    C --> | Extend the Middle Climber to L3 | D(Lock on to L3 with Hold climbers)
    D --> E[Climb Finished]
```