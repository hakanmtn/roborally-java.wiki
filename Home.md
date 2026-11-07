## RoboRally Project Documentation

- [Game rules](https://github.com/hakanmtn/roborally-java/blob/main/docs/game-rules.md)
- [Domain model and design decisions](https://github.com/hakanmtn/roborally-java/blob/main/docs/domain-model.md)
- [UML class diagram](https://github.com/hakanmtn/roborally-java/blob/main/docs/domain-model-diagram.md)
- [Project roadmap](https://github.com/hakanmtn/roborally-java/issues/1)

## Development log

### M1 — Domain Model & UML

Documented the core game rules and reviewed the domain model against
card placement, robot pushing and reboot scenarios.

MovementService checks the entire push chain before moving any robot.
This keeps all robots in their original positions if a wall blocks
any edge in the chain.

### M2 — Application Core & Chat

The first task is to set up a reproducible Java build. This milestone
also covers the initial application structure, TCP chat, a basic
JavaFX window and a JSON protocol proposal.
