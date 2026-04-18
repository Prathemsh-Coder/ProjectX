# Prototype & Idea Implementation

## The Problem
Large crowd gatherings are prone to sudden density spikes, which can lead to stampedes or safety hazards. Current security systems rely heavily on passive CCTV cameras and human monitoring, which is slow to react to rapidly developing situations.

## Our Solution (The Prototype)
CrowdPulse is an active, edge-to-cloud AI telemetry prototype. Instead of just recording video, it instantly converts physical camera feeds into structured safety data, using AI to monitor density and LLMs to automate operator responses.

### Implementation Details
We implemented the prototype using four focused layers:

1. **Edge Capture:** A physical Android phone acts as the edge camera. By using Android CameraX, we avoid heavy video streaming protocols (RTSP/WebRTC) and instead push compressed JPEG bytes via WebSockets for zero latency.
2. **AI Processing:** A local Python FastAPI server acts as the processing node. It runs Ultralytics YOLOv8 for precise person detection. It also computes a density heatmap mathematically based on bounding boxes.
3. **LLM Decision Engine:** If the crowd enters a "RED" state (too dense), the system sends the last 30 seconds of telemetry to a Groq Llama-3.1 model. The LLM generates two things:
   - A short, actionable TTS instruction for the dashboard to speak aloud to operators on the ground.
   - A formal situation report saved to the database.
4. **Physical Escalation:** If an administrator doesn't acknowledge the RED state within 60 seconds, the system integrates with Twilio to place a physical phone call with an automated warning message.

### Real-World Testing & Feasibility
The prototype validates that we can maintain 0-latency streaming from an edge node to an AI server, and immediately down to a web dashboard. The WebSocket architecture proves that heavy HTTP teardown overhead is unnecessary for rapid frame transmission.
