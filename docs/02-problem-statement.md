### Business Problem
- A fleet operator manages billions of connected vehicles across multiple cities.
```text
Each vehicle sends:
    - Latitude
    - Longitude
    - Speed
    - Vehicle Status
    - Timestamp
    
every few seconds.
```
#### Business Requirements
- Real-time vehicle tracking
- Fleet visibility dashboard
- Route deviation detection
- Ability to scale to millions of vehicles

##### Challenges in Traditional Architecture
##### Challenge 1: High Concurrent Traffic

| Fleet Size | Frequency | Events / Second (RPS) | Events / Minute | Events / Hour |
| :--- | :--- | :--- | :--- | :--- |
| **1 Million** | Every 5 sec | 200,000 | 12 Million | 720 Million |
| **2 Million** | Every 5 sec | 400,000 | 24 Million | 1.44 Billion |
| **5 Million** | Every 5 sec | 1,000,000 | 60 Million | 3.6 Billion |

##### Challenge 2: Resource Utilization
```text
Blocking I/O causes:
    - Excessive thread creation
    - Higher memory consumption
    - Context switching overhead
    - Increased infrastructure costs
```

##### Challenge 3: Traffic Spikes
```text
Vehicles may reconnect simultaneously after:

    - Network outage
    - Device restart
    - Gateway recovery

Result:

    - Kafka consumer lag
    - Database overload
    - Service degradation
```

##### Challenge 4: Real-Time Processing
```text
Business teams require near real-time visibility.

Latency requirements:

    - Location update < 1 second
    - dashboard refresh in seconds
    - Event processing in real-time
```