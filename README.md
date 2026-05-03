# Hiero Event Observation PoC

This repository contains the Proof of Concept (PoC) for the Smart Contract Event and Log Observation API implemented within the `hiero-enterprise-java` framework.

## Overview

The goal of this PoC is to provide a high-level Java API for observing smart contract events on a Hiero-based network (e.g., Hedera). It simplifies the complex interaction with Mirror Node logs by providing a polling-based observer and Spring Boot auto-configuration.

## Contents

- [**docs/**](./docs/): Detailed design and usage documentation.
  - [Design Specification](./docs/events-logs-design.md)
  - [Usage Guide](./docs/events-logs-usage.md)
- [**sample/**](./sample/): A Spring Boot sample application demonstrating the API.
- [**TestEventContract.sol**](./TestEventContract.sol): Sample Solidity contract used for testing.

## Implementation Details

The core implementation has been integrated into the following modules in the `hiero-enterprise-java` repository:
- `hiero-enterprise-base`: Core API and `DefaultEventObserver`.
- `hiero-enterprise-spring`: Spring Boot auto-configuration and `HieroEventSubscriber`.

## How to Run

1. Clone `hiero-enterprise-java` and run `./mvnw install -DskipTests`.
2. Navigate to the `sample/` directory in this repo (or the one in the main repo).
3. Configure your `application.properties` with Hedera credentials.
4. Run `mvn spring-boot:run`.

---
*Mentorship Project: Hiero Enterprise Event Observation*
