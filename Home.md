## RoboRally Project Documentation

This repository is an independent rebuild of a RoboRally project originally
developed during the Softwareentwicklungspraktikum at LMU.

- [Game rules](https://github.com/hakanmtn/roborally-java/blob/main/docs/game-rules.md)
- [Domain model and design decisions](https://github.com/hakanmtn/roborally-java/blob/main/docs/domain-model.md)
- [UML class diagram](https://github.com/hakanmtn/roborally-java/blob/main/docs/domain-model-diagram.md)
- [Architecture decisions](https://github.com/hakanmtn/roborally-java/blob/main/docs/architecture-decisions.md)
- [JSON protocol proposal](https://github.com/hakanmtn/roborally-java/blob/main/docs/json-protocol.md)
- [Project roadmap](https://github.com/hakanmtn/roborally-java/issues/1)

## Development log

### M1 — Domain Model & UML

Documented the core game rules and reviewed the domain model against
card placement, robot pushing, and reboot scenarios.

The planned movement design validates the entire push chain before moving
any robot. If a wall blocks an edge in the chain, no robot should move.
This behavior is not implemented yet.

### M2 — Application Core & Chat

#### Build and testing

Set up the Java 22 build with Maven Wrapper and JUnit
([#5](https://github.com/hakanmtn/roborally-java/issues/5)).

#### TCP and JavaFX chat

Connected the JavaFX chat client to the TCP server
([#7](https://github.com/hakanmtn/roborally-java/issues/7)).

I tested chat with two windows: each message appeared once in both.
After closing one window, the other could still send and receive messages.
Stopping the server displayed a disconnection message and disabled Send.
Starting the client without a running server displayed a connection error.

Connection and receiving operations run outside the JavaFX Application
Thread. UI updates use Platform.runLater.

See the [architecture decisions](https://github.com/hakanmtn/roborally-java/blob/main/docs/architecture-decisions.md).

#### Protocol proposal

Documented the connection, lobby, setup, and gameplay flows in the
[JSON protocol proposal](https://github.com/hakanmtn/roborally-java/blob/main/docs/json-protocol.md),
based on course protocol version 0.1
([#8](https://github.com/hakanmtn/roborally-java/issues/8)).

One JSON object per line is the proposed message framing.
Compatibility with the course reference implementation remains to be verified.

#### Java domain model

Implemented and merged the domain model skeleton
([#29](https://github.com/hakanmtn/roborally-java/issues/29)).

- Added players, robots, programs, and registers.
- Added boards, cells, and board element types.
- Added player card collections, robot progress state, and damage supply.
- Added constructor validation and protected collection access.
- Verified independence between separate model instances.
- Organized models and tests into packages by responsibility.
- Aligned the UML with the implementation, including deriving Antenna
  position from its containing Cell.
- Added a MovementService skeleton with Board and Game dependencies.

Final local validation: `./mvnw clean test` — 68 tests passed,
with no failures or errors.

#### Scope at the end of M2

The application foundation, chat, protocol proposal, and domain model
skeleton are in place.

Movement rules, pushing, card effects, deck and damage-stock initialization,
and complete-map validation are not implemented yet.

Implementation of all message types from protocol version 0.1 is planned
for M3.