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

Set up the Java 22 build with Maven Wrapper and JUnit ([#5](https://github.com/hakanmtn/roborally-java/issues/5)).

Connected the JavaFX chat client to the TCP server ([#7](https://github.com/hakanmtn/roborally-java/issues/7)).
I tested chat with two windows: each message appeared once in both, and after
I closed one window, the other could still send and receive messages.
See the [chat design decision](https://github.com/hakanmtn/roborally-java/blob/main/docs/architecture-decisions.md).

Documented the connection, lobby, setup and gameplay flows in the
[JSON protocol proposal](https://github.com/hakanmtn/roborally-java/blob/main/docs/json-protocol.md),
based on course protocol version 0.1 ([#8](https://github.com/hakanmtn/roborally-java/issues/8)).