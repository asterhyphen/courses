### Step 1: Decide Requirements
- ***Functional:*** Actual functionality
- ***Non Functional:*** Speed, Latency, Performance, Availability etc

### Step 2: Capacity Estimation
- Decision of number of servers, caches and databases. 
- Includes DAV/MAV (Daily/monthly active users), throughput (requests in and out), server/memory, network/bandwidth

### Step 3: API Design
Specify functional requirements technically.
- Endpoint: Door to specific part of system like uploading, streaming etc
- Body: Input like video
- Response: Output after API request
Ex: POST */videos* (endpt) *....* (body) and *response*
We do API Design before anything because it serves as guideline for devs and increases clarity in communication between devs as well as project managers such that they understand the system properly.

### Step 4: High level Design
Box type diagrams for communication and adding entities as u go. We go with simple design first and then move on to designing complex diagrams.

### Step 5: Deep dive
DB Selection, DB modeling, SQL/NoSQL