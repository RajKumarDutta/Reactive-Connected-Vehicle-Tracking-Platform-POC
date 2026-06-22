# Functional Requirements (FR)

## FR-1 Vehicle Telemetry Generation

The system shall simulate vehicle GPS telemetry data including:

* Vehicle ID
* Latitude
* Longitude
* Speed
* Timestamp
* Vehicle Status

---

## FR-2 Telemetry Publishing

The Vehicle Simulator shall publish telemetry events every 5 seconds.

---

## FR-3 Event Streaming

The system shall publish telemetry events to Kafka topics for downstream processing.

---

## FR-4 Event Consumption

The Reactive Consumer shall consume telemetry events from Kafka in real-time.

---

## FR-5 Location Processing

The system shall process incoming telemetry events and validate:

* Vehicle ID
* GPS Coordinates
* Timestamp
* Event Structure

---

## FR-6 Data Persistence

The system shall store processed telemetry data in PostgreSQL.

---

## FR-7 Fleet Visibility

The system shall provide vehicle location information for fleet monitoring purposes.

---

## FR-8 Fault Tolerance

The system shall continue processing telemetry events even during temporary spikes in incoming traffic.

---

## FR-9 Event Replay

The system shall support replaying historical telemetry events from Kafka.

---

## FR-10 Scalability Testing

The system shall support simulation of multiple vehicles simultaneously for load testing.
