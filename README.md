# Face Recognition Attendance System (FRAS)

A professional, high-performance, real-time facial recognition attendance system featuring a decoupled architecture with a FastAPI backend engine, a MongoDB database, and a Next.js frontend management dashboard. 

The system leverages advanced machine learning models (MTCNN & InsightFace) to identify faces dynamically through live WebSocket camera streams, offering multi-tenant class isolation, automated environment optimizations (blur detection, low-light enhancement), and a rich analytics dashboard.

---

## 1. System Architecture & High-Level Workflow

The application is split into two primary layers:
1. **Backend Engine (`FYP-Backend`)**: Exposes REST and WebSocket endpoints for student management, registration, real-time face matching, and reporting.
2. **Frontend Client (`FYP-Frontend`)**: A responsive Next.js administration portal that displays analytics, registers students, manages subjects, and streams camera feeds directly to the backend.

```mermaid
graph TD
    %% Frontend Components
    subgraph Frontend Client [Next.js App Router]
        UI[Client UI Dashboard] -->|Webcam Video Frames| WS_Client[WebSocket Client]
        UI -->|HTTP requests / Form Data| API_Client[useApiClient Custom Hook]
    end

    %% Backend Components
    subgraph Backend Engine [FastAPI / Python]
        WS_Server[WebSocket Server: /ws/camera]
        REST_API[REST Controllers: /students, /attendance, /auth]
        
        %% Pipeline
        Pipeline[Face Recognition Pipeline]
        Detect[MTCNN Detector]
        Align[CLAHE & Variance Enhancements]
        Embed[InsightFace Model buffalo_l]
        Match[Cosine Proximity Matcher]
    end

    %% DB Storage
    subgraph Storage [MongoDB Community Server]
        AuthCollection[Admin Auth / Users]
        StudentCollection["students-{class_name}"]
        AttendanceCollection["attendance-{class_name}"]
    end

    %% Interconnection
    WS_Client <-->|Live base64 Frames & Results| WS_Server
    API_Client <-->|REST Queries & JWT Auth Header| REST_API
    
    WS_Server -->|Base64 Decode| Pipeline
    REST_API -->|CRUD Operations| Storage
    
    Pipeline --> Detect
    Detect --> Align
    Align --> Embed
    Embed --> Match
    Match -->|Query Isolation| StudentCollection
    Match -->|Log Mark Event| AttendanceCollection
```

---

## 2. Directory Structure

```
FYP/
├── README.md                      # Unified project documentation
├── FYP-Backend/                   # Backend API engine repository
│   ├── app/                       # FastAPI application module
│   │   ├── api/                   # REST API controllers & routers
│   │   ├── core/                  # Database connections & global configs
│   │   ├── crud/                  # DB query operators
│   │   ├── models/                # Pydantic schemas & DB models
│   │   ├── services/              # ML face recognition services
│   │   └── utils/                 # Utility scripts & helpers
│   ├── datasets/                  # Uploaded student images
│   ├── ml/                        # Face embedding cache databases (.npy structures)
│   ├── requirements.txt           # Python application dependencies
│   ├── README.md                  # Backend-specific README
│   └── SETUP.md                   # Backend local environment setup guide
└── FYP-Frontend/                  # Frontend Next.js client repository
    ├── src/                       # Frontend application source
    │   ├── app/                   # App Router pages & layouts
    │   ├── components/            # Reusable UI components & metrics cards
    │   ├── config/                # Central API connection mapping
    │   ├── hooks/                 # Custom React hooks (auth, dashboard, API clients)
    │   ├── providers/             # Global Context Providers (theme, state)
    │   └── types/                 # TypeScript type interfaces
    ├── package.json               # Node.js project configuration
    ├── README.md                  # Frontend-specific README
    └── SETUP.md                   # Frontend local environment setup guide
```

---

## 3. Technology Stack & Key Libraries

### Backend Engine (`FYP-Backend`)
- **FastAPI**: Asynchronous web framework for high-throughput API endpoints and WebSocket channels.
- **MongoDB**: NoSQL database utilized for storing admin profiles, student registries, and attendance records.
- **MTCNN (Multi-task Cascaded Convolutional Networks)**: For fast, multi-face bounding box extraction and alignment.
- **InsightFace (`buffalo_l` model pack)**: Extracting robust, 512-dimensional facial spatial vector embeddings.
- **ONNX Runtime (CPU)**: Execution engine for high-performance machine learning inference.
- **Passlib (`sha256_crypt`)**: Secure password hashing with light configurations tailored for fast startup seeding and compatibility on Windows environments.

### Frontend Client (`FYP-Frontend`)
- **Next.js (App Router) & React 19**: Modern UI rendering and client-side page routing.
- **Tailwind CSS 4 & PostCSS**: Custom component layouts and rapid responsive styling.
- **Framer Motion**: Smooth animations, hover state effects, and transitions.
- **Recharts**: Dynamic dashboard analytics representing attendance trends.
- **jsPDF & jsPDF-AutoTable**: Client-side attendance report formatting and PDF compilation.
- **SheetJS (xlsx)**: Binary spreadsheet creation for Excel spreadsheet generation.

---

## 4. Key Core Features & Algorithms

### 4.1 Facial Recognition Pipeline
1. **Frame Throttling**: The system caps frame processing frequency to a maximum of **6.6 FPS** (minimum `0.15s` delay between consecutive face checks) to prevent high CPU utilization.
2. **Blur Detection**: Calculates the **Laplacian variance** of grayscale frames. Any frame with a variance below `85.0` is discarded to prevent reading blurred facial frames.
3. **Low-Light Enhancement**: Triggers when the mean pixel intensity of a frame falls below `80.0`. It converts the image to **LAB color space**, applies **CLAHE (Contrast Limited Adaptive Histogram Equalization)** to the L-channel (clip limit: `3.0`, grid size: `8x8`), and returns it to RGB space to increase detector sensitivity.
4. **Face Comparison**: Measures similarity using **Cosine Proximity**:
   $$\text{Similarity}(\mathbf{u}, \mathbf{v}) = \frac{\mathbf{u} \cdot \mathbf{v}}{\|\mathbf{u}\| \|\mathbf{v}\|}$$
   A match is recorded if the proximity score is $\ge$ **0.6** (configured in `RECOGNITION_THRESHOLD`). Otherwise, the system logs the identity as `UNKNOWN`.

### 4.2 Class Isolation (Zero-Leakage Multi-Tenancy)
Instead of matching a scanned face against the entire global database, MongoDB collections are generated dynamically per class (e.g. `students-{class_name}` and `attendance-{class_name}`). When the camera interface streams video, the backend uses the class query tag (e.g., `class_tag=BSCS-8B`) to load only the corresponding cached embeddings from `ml/` and restrict matching strictly to students enrolled in that specific class.

### 4.3 Secure Token Authorization Lifecycle
- **JWT Creation**: Admin credentials are sent to the `/auth/login` endpoint. A successful login returns a JWT signature using `SECRET_KEY` and the `HS256` hashing algorithm.
- **Interception & Autopayload**: The custom [useApiClient.ts](file:///e:/Umair%20Folder/FYP/FYP-Frontend/src/hooks/useApiClient.ts) hook intercepts requests, retrieves the JWT token from `localStorage` (`fras_access_token`), and automatically injects it as an HTTP header: `Authorization: Bearer <token>`.
- **Automatic 401 Redirect**: If the backend returns an HTTP `401 Unauthorized` status (due to token expiration or invalidity), the client immediately clears the local token storage and redirects the administrator to the landing/login route `/`.

---

## 5. Environment Variables Structure

### Backend Config
Create a `.env` file at the root of the `FYP-Backend` directory:
```env
# MongoDB Connection String
MONGO_URI=mongodb://localhost:27017/attendance_db

# JWT Hashing Configuration
SECRET_KEY=yoursecretkeyhere
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

### Frontend Config
The API endpoints are centralized inside the React configuration file: [src/config/api.ts](file:///e:/Umair%20Folder/FYP/FYP-Frontend/src/config/api.ts). You can configure the backend base URLs here:
- **API Base URL**: `http://127.0.0.1:8000`
- **WebSocket Base URL**: `ws://127.0.0.1:8000`

---

## 6. System Setup & Installation Guide

### Prerequisites
- **Python**: Version **3.10 to 3.13** (must be added to PATH).
- **Node.js**: Version **v18.x or v20.x+** (LTS versions recommended).
- **MongoDB Community Server**: Running locally on port `27017`.
- **C++ Compilation Tools** (Windows only): Required to compile the `insightface` package. Download and install [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) and select the **"Desktop development with C++"** workload during installation.

---

### Step-by-Step Setup Guide

#### Step 1: Clone the Repository & Configure MongoDB
1. Open a terminal and navigate to the project directory root.
2. Launch MongoDB on your local server:
   - On Windows, verify that the **MongoDB Server (MongoDB)** system service is running in `services.msc` or execute in an elevated terminal:
     ```cmd
     net start MongoDB
     ```
   - On macOS or Linux via Homebrew:
     ```bash
     brew services start mongodb-community@7.0
     ```

#### Step 2: Install and Run the Backend Engine
1. Navigate to the backend directory:
   ```bash
   cd FYP-Backend
   ```
2. Create and activate a Python virtual environment:
   ```bash
   # Create environment
   python -m venv myvenv313

   # Activate on Windows (PowerShell):
   .\myvenv313\Scripts\Activate.ps1
   # Activate on Windows (CMD):
   .\myvenv313\Scripts\activate.bat
   # Activate on Linux/macOS:
   source myvenv313/bin/activate
   ```
3. Upgrade package installers and install libraries:
   ```bash
   python -m pip install --upgrade pip setuptools wheel
   pip install -r requirements.txt
   ```
4. Define your environment configuration:
   Create a `.env` file inside the `FYP-Backend` directory matching the layout in [Section 5](#5-environment-variables-structure).
5. Start the backend development server:
   ```bash
   uvicorn app.main:app --reload
   ```
   - REST API endpoints will start serving at `http://127.0.0.1:8000`.
   - The interactive OpenAPI documentation will be served at `http://127.0.0.1:8000/api/docs`.
   - **Default Admin Seed Credentials** will be registered automatically:
     - **Email**: `admin@fyp.com`
     - **Password**: `admin123`

#### Step 3: Install and Run the Frontend Client
1. Open a second terminal window and navigate to the frontend folder:
   ```bash
   cd FYP-Frontend
   ```
2. Install the node package dependencies:
   ```bash
   npm install
   ```
3. Verify connection configuration:
   Review [src/config/api.ts](file:///e:/Umair%20Folder/FYP/FYP-Frontend/src/config/api.ts). Ensure the URL constants match the address of your running FastAPI server.
4. Launch the Next.js client application:
   ```bash
   npm run dev
   ```
5. Open [http://localhost:3000](http://localhost:3000) in your web browser. You will be redirected to the login panel. Use the default admin credentials (`admin@fyp.com` / `admin123`) to enter the dashboard.

---

## 7. REST API & WebSocket Specifications

### 7.1 REST API Routes

| Method | Route Path | Authorization | Request Body | Success Code & Response Description |
|---|---|---|---|---|
| **POST** | `/auth/login` | No | Form urlencoded (`username`, `password`) | `200 OK` returns Access Token payload. |
| **GET** | `/auth/users` | Yes | None | `200 OK` returns list of all system users. |
| **POST** | `/auth/users` | Yes | User Signup JSON schema | `201 Created` returns info of created user. |
| **DELETE** | `/auth/users/{email}` | Yes | None | `200 OK` verifies deletion response. |
| **POST** | `/students/register` | Yes | Multi-part form data with 5 face images | `201 Created` returns success and generated embeddings. |
| **POST** | `/students/enroll` | Yes | Multi-part form metadata with 5 face images | `201 Created` triggers registry embedding recalculation. |
| **GET** | `/students/list` | No | Query parameters (`skip`, `limit`, `class_name`) | `200 OK` returns registered student list. |
| **DELETE** | `/students/{student_id}` | Yes | Query parameter (`class_name`) | `200 OK` returns deleted validation status. |
| **POST** | `/attendance/mark` | Yes | JSON containing student ID, class & status | `201 Created` returns manual attendance log status. |
| **POST** | `/attendance/mark-from-image` | Yes | Multipart Form (`class_name` & static image) | `200 OK` returns list of recognized faces and stats. |
| **GET** | `/attendance/` | No | Query filters (`skip`, `limit`, `student_id`, `date`, `class_name`) | `200 OK` list logs in specific collections. |
| **PUT** | `/attendance/{attendance_id}`| Yes | JSON status updates | `200 OK` logs updated attendance field. |
| **POST** | `/api/classes/create` | No | JSON (`class_name`) | `201 Created` setups new collection structures in MongoDB. |
| **DELETE** | `/classes/{class_name}` | Yes | None | `200 OK` clears database collections. |
| **GET** | `/classes/{class_name}/export-attendance`| Yes| None | `200 OK` starts streaming downloadable Excel sheet. |
| **GET** | `/dashboard/stats` | Yes | None | `200 OK` aggregates total system numbers. |
| **GET** | `/health` | No | None | `200 OK` returns runtime parameters and server states. |

### 7.2 WebSocket Endpoint: Live Video Sync
Connect URL: `ws://127.0.0.1:8000/ws/camera/{session_id}?class_tag={class_name}&course_name={course}&course_code={code}`

#### Client frame dispatch (JSON):
```json
{
  "type": "frame",
  "data": "base64_encoded_jpeg_string"
}
```

#### Server match sync (JSON):
```json
{
  "type": "match_result",
  "timestamp": "2026-06-21T09:30:00Z",
  "faces_detected": 1,
  "newly_marked": 1,
  "marked_today": 1,
  "matches": [
    {
      "student_id": "22-NTU-CS-1192",
      "name": "John Doe",
      "confidence": 0.89,
      "bbox": [100, 150, 250, 300],
      "status": "newly_marked"
    }
  ]
```

---

## 8. Deployment & Production Compiling

### Backend Deployment
For production deployment, avoid using the `--reload` parameter:
```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4
```
Ensure you have configured a secure, unique `SECRET_KEY` in your production environment variables.

### Frontend Deployment
For staging and production deployment:
1. Compile the production bundles:
   ```bash
   npm run build
   ```
2. Serve the compiled application:
   ```bash
   npm run start
   ```

---

## 9. References & Linked Documentation

For more specific setups and troubleshooting steps:
- **Backend Setup & Architecture Details**: Check [FYP-Backend/README.md](file:///e:/Umair%20Folder/FYP/FYP-Backend/README.md) and [FYP-Backend/SETUP.md](file:///e:/Umair%20Folder/FYP/FYP-Backend/SETUP.md).
- **Frontend Panel Layouts & Custom Hooks**: Check [FYP-Frontend/README.md](file:///e:/Umair%20Folder/FYP/FYP-Frontend/README.md) and [FYP-Frontend/SETUP.md](file:///e:/Umair%20Folder/FYP/FYP-Frontend/SETUP.md).
- **Core Pipeline Implementation**:
  - [face_detector.py](file:///e:/Umair%20Folder/FYP/FYP-Backend/app/services/face_detector.py) (Blur detection & low-light enhancements).
  - [face_embedder.py](file:///e:/Umair%20Folder/FYP/FYP-Backend/app/services/face_embedder.py) (Buffalo_l models integration).
  - [face_matcher.py](file:///e:/Umair%20Folder/FYP/FYP-Backend/app/services/face_matcher.py) (Cosine similarity calculation).
  - [useApiClient.ts](file:///e:/Umair%20Folder/FYP/FYP-Frontend/src/hooks/useApiClient.ts) & [useAuth.ts](file:///e:/Umair%20Folder/FYP/FYP-Frontend/src/hooks/useAuth.ts) (Token authorizations and interceptors).
