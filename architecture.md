# System Design & Workflow

CrowdPulse is divided into four fully decoupled services:

## 1. The Core Components

1. **Android App (`/app`) - The Edge Node**
   - **Tech:** Kotlin, CameraX, OkHttp WebSockets.
   - **Role:** Captures physical video from a phone's camera.
   - **Workflow:** A custom `SmartController` intercepts the raw camera stream, mathematically compresses the frames into lightweight JPEGs, and streams them via a persistent WebSocket connection to the backend.

2. **Python Backend (`/backend`) - The AI Brain**
   - **Tech:** Python, FastAPI, OpenCV, Ultralytics YOLOv8, MongoDB, Groq, Twilio.
   - **Role:** The central orchestrator. It handles WebSocket connections, orchestrates the AI processing, generates telemetry, and dispatches alerts.
   - **Workflow:** It uses the `yolov8m.pt` model to detect people, generate bounding boxes, and compute a dynamic density heatmap over the image using mathematical Gaussian spread.

3. **Live Web Dashboard (`/web`) - The Command Center**
   - **Tech:** HTML5, TailwindCSS, Vanilla JavaScript.
   - **Role:** For event security officers to actively monitor a live session.
   - **Workflow:** Achieves zero-latency streaming by receiving raw Base64 JSON strings from the WebSocket and directly injecting them into the browser DOM (`<img src="data:image/jpeg;base64,...">`).

4. **Org Portal (`/org-portal`) - The Analytics Hub**
   - **Tech:** HTML/CSS/JS (configured for Vercel deployment).
   - **Role:** A persistent web application for administrators to view historical analytics, read AI-generated incident reports, and replay frames using MongoDB's storage.

## 2. The End-to-End Data Pipeline

1. **Session Initialization:** 
   The Web Dashboard creates a session and gets a 6-character code (e.g., `A1B2C3`). The Android App operator inputs this code. Both devices establish a persistent, bidirectional WebSocket connection to the FastAPI server.
   
2. **The Capture & Transmit Loop:**
   The Android `CameraX` engine captures a raw frame. The `SmartController` compresses it into a JPEG byte array and instantly pushes it over the `OkHttp` WebSocket.

3. **AI Inference:**
   The Backend converts the bytes to a NumPy array and passes it to **YOLOv8**. The Backend applies logic rules based on crowd counts: 
   - `< 5 people` = **GREEN** (Safe)
   - `5 to 10 people` = **YELLOW** (Moderate)
   - `> 10 people` = **RED** (High Density / Breach)

4. **Data Routing & Storage:**
   The Backend converts the processed image back into a Base64 string and bundles it with the status data into a JSON payload. It blasts this JSON over the WebSocket to the dashboard. It also saves the frame metadata to **MongoDB Atlas**.
