# Non-Functional Requirements (NFR)

## NFR-1 Performance

* System shall process telemetry events with average latency below 1 second.
* System shall support at least 12,000 telemetry events per minute.

---

## NFR-2 Scalability

* System shall support scaling from 1,000 simulated vehicles to 10,000+ vehicles without major architectural changes.
* Kafka consumers shall scale horizontally through consumer groups.

---

## NFR-3 Availability

* System shall remain operational during traffic spikes and temporary service interruptions.
* No single telemetry event should impact overall system availability.

---

## NFR-4 Reliability

* Telemetry events shall be processed reliably using Kafka durability mechanisms.
* System shall recover from consumer restarts without data loss.

---

## NFR-5 Backpressure Handling

* Consumer shall regulate event consumption rate using Reactive Streams backpressure.
* System shall prevent OutOfMemory (OOM) failures during burst traffic.

---

## NFR-6 Resource Efficiency

* System shall utilize non-blocking I/O to minimize thread consumption.
* Memory utilization shall remain stable under sustained load.

---

## NFR-7 Observability

* System shall expose metrics for:

    * Throughput
    * Consumer Lag
    * Processing Latency
    * Error Rate

---

## NFR-8 Maintainability

* Components shall be loosely coupled through Kafka.
* Services shall be independently deployable and scalable.

---

## NFR-9 Extensibility

* Architecture shall support future capabilities such as:

    * Route Deviation Detection
    * Location History
    * Current Location Tracking
    * Driver Analytics
    * Predictive Maintenance
    * Real-Time Dashboards

