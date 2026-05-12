# 🚀 navFlux – Lane-Aware Multi-Robot Traffic Control System

navFlux is an intelligent multi-robot traffic simulation system designed to manage robot movement efficiently in structured environments such as warehouses and factories. It uses lane-based rules, congestion awareness, and pathfinding algorithms to ensure smooth and collision-free navigation. 

---

## 🧠 Key Features

- 🚗 Lane-aware robot navigation  
- 🤖 Multi-robot coordination system  
- 📊 Real-time simulation updates  
- 🧭 A* pathfinding algorithm for optimal routing  
- ⚠️ Collision avoidance and traffic control  
- 📡 REST API-based architecture  

---

## ⚙️ Tech Stack

### Frontend
- React / Vite
- JavaScript / HTML / CSS
- Hosted on Vercel

### Backend
- FastAPI (Python)
- Uvicorn server
- Hosted on Render

### Other Tools
- Graph-based simulation logic
- GitHub for version control

---

## 🔗 System Architecture

```

Frontend (Vercel)  --->  Backend API (Render)
|                         |
|------ HTTP Requests ----|

```

---

## 📡 API Base URL

```

[https://navflux.onrender.com](https://navflux.onrender.com)

```

Example:
```

GET /robots
POST /move

```

---

## 📁 Project Structure

```

navFlux/
│
├── backend/
│   ├── app/
│   │   └── main.py
│   ├── requirements.txt
│
├── frontend/
│   ├── src/
│   ├── public/
│
└── README.md

````

---

## ▶️ Run Locally

### 🔹 Backend Setup (FastAPI with Uvicorn)

```bash
cd backend
pip install -r requirements.txt
python -m pip install websockets wsproto  # For WebSocket support
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
```

**Backend will run on:** `http://localhost:8000`
- API Docs: `http://localhost:8000/docs` (Swagger UI)
- WebSocket endpoint: `ws://localhost:8000/ws/stream`

---

### 🔹 Frontend Setup (React + Vite)

**In a separate terminal:**

```bash
cd frontend
npm install
npm run dev
```

**Frontend will run on:** `http://localhost:5173`
- Development server with hot reload enabled

---

### 🔹 Running Both Services Together

1. **Terminal 1 - Start Backend:**
   ```bash
   cd backend && python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
   ```

2. **Terminal 2 - Start Frontend:**
   ```bash
   cd frontend && npm run dev
   ```

3. **Open browser:** `http://localhost:5173`

---

## 🔐 Environment Variables (Optional)

For frontend (`.env` file or via build config):

```
VITE_API_URL=http://localhost:8000  # Local development
VITE_API_URL=https://navflux.onrender.com  # Production
```

---

## 📡 Backend API Documentation

### Key Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/` | Health check |
| GET | `/robots` | Get all robots |
| GET | `/map` | Get node map |
| GET | `/heatmap` | Get congestion heatmap |
| GET | `/simulate/metrics` | Get simulation metrics |
| POST | `/api/config` | Configure simulation (fleet size, density) |
| POST | `/simulate/start` | Start simulation |
| POST | `/simulate/step` | Step simulation |
| POST | `/simulate/reset` | Reset simulation |
| WS | `/ws/stream` | WebSocket for real-time updates |

### WebSocket Example

```javascript
const ws = new WebSocket('ws://localhost:8000/ws/stream');
ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log('Simulation Update:', data);
};
```

---

## 🎨 Frontend Components

- **SimulationCanvas**: 3D visualization of robots and lanes
- **ControlPanel**: Simulation controls (start, pause, step)
- **Metrics**: Real-time performance metrics
- **Heatmap**: Lane congestion visualization
- **ConfigScreen**: Initial setup (fleet size, density)

---

## ⚠️ Important Notes

* Backend is hosted on free tier → may take a few seconds to wake up
* Ensure CORS is enabled in FastAPI
* Use correct API URL in frontend

---

## 🧪 Testing

You can test backend APIs using:

```
https://navflux.onrender.com/docs
```

(FastAPI Swagger UI)

---

## 🎯 Use Case

* Warehouse automation systems
* Factory robot coordination
* Traffic simulation research
* Multi-agent system development

---

## ⭐ Future Enhancements

* Real-time visualization improvements
* AI-based traffic prediction
* Scalable multi-lane system
* Integration with physical robots

---


Just tell 👍
```
