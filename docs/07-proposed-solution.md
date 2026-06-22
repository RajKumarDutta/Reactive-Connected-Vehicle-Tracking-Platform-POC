##### Reactive Event-Driven Vehicle Tracking Platform
```text
Technology Stack
    - Java 17
    - Spring Boot 4.1.0
    - Spring WebFlux
    - Project Reactor
    - Reactive Kafka
    - Reactive PostgreSQL
    - Reactive Redis
    - Docker
```
---

##### Vehicle Simulator

```text
Since real vehicle GPS data is unavailable for POC development, a 
Vehicle Simulator generates telemetry streams.

Example Route:

[
  {"lat":12.9716,"lng":77.5946},
  {"lat":12.9720,"lng":77.5951},
  {"lat":12.9724,"lng":77.5958},
  {"lat":12.9728,"lng":77.5965}
]

Telemetry generation:

Flux.interval(Duration.ofSeconds(5))
    .map(i -> coordinates.get(i.intValue() % coordinates.size()))
    .subscribe(this::sendLocation);

Capabilities:

    - Simulate millions of vehicles
    - Repeatable test scenarios
    - Controlled traffic generation
    - Easy scalability testing
```

---

##### Why Reactive Programming?
```text
Reactive Programming enables:

Non-blocking processing
    - Event streaming
    - Efficient resource utilization
    - Backpressure support
    - High throughput

Instead of:

1 Request = 1 Thread

Reactive Model:

N Requests = Few Event Loop Threads

This significantly improves scalability.
```
---

#### Backpressure Implementation
```text
Problem

Consumer receives data slower than producer generates it.

Without backpressure:

    - Memory growth
    - Queue overflow
    - Service crash
Solution

Reactive Streams Specification

Components:

    - Publisher
    - Subscriber
    - Subscription
    - Backpressure

Consumer explicitly controls demand.

Example:

subscription.request(100);

Benefits:

    - Controlled processing
    - Stable memory usage
    - Predictable performance
```
---
##### Kafka Integration
```text
Kafka acts as the event streaming backbone.

Benefits:

Decoupling

Vehicle Simulator and Processing Service are independent.

Durability

Events persisted safely.

Scalability

Partition-based horizontal scaling.

Replayability

Historical events can be reprocessed.
```