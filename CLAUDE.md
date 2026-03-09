# CLAUDE.md — Netflix-BIU Codebase Guide

## Project Overview

Netflix-BIU is a full-stack Netflix clone with four main components:
- **MainApi**: Node.js/Express REST API + React frontend (served together)
- **netflix-web**: React 18 single-page application
- **netflix-android**: Native Android app (MVVM architecture)
- **RecommendationSystem**: C++20 TCP socket server for movie recommendations

All services are orchestrated with Docker Compose.

---

## Repository Structure

```
Netflix-BIU/
├── docker-compose.yml          # Orchestrates all services
├── MainApi/                    # Node.js backend + React frontend build
│   ├── app.js                  # Express entry point
│   ├── controllers/            # Route handler logic
│   ├── models/                 # Mongoose schemas
│   ├── routes/                 # Express routers (auth middleware here)
│   ├── services/               # Business logic layer
│   ├── middleware/             # Multer upload middleware
│   ├── utils/                  # socketClient.js (TCP IPC)
│   ├── config/                 # .env.prod (NOT committed, must be created)
│   ├── public/uploads/         # Uploaded images and videos
│   ├── test/                   # Python integration test suite
│   └── Dockerfile              # Multi-stage: React build → Node.js API
├── netflix-web/                # React 18 SPA
│   └── src/
│       ├── App.js              # Routing + theme management
│       └── components/         # Admin/, Home/, Login/, Utils/, FirstPage/
├── netflix-android/            # Android (Java, MVVM)
│   └── app/src/main/java/
│       ├── Api/                # Retrofit API interfaces
│       ├── Entities/           # Data models
│       ├── ViewModels/         # MVVM ViewModels
│       ├── Views/              # Activities
│       ├── Database/           # Room persistence
│       ├── Adapters/           # RecyclerView adapters
│       └── Utils/              # Constants, SessionManager, TopMenuManager
├── RecommendationSystem/       # C++20 socket server
│   └── src/
│       ├── Commands/           # add, recommend, post, patch, delete
│       ├── Server/             # Socket server + thread pool
│       ├── Menus/              # Console and socket menus
│       ├── DataManagement/     # FilePersistence, DataManager
│       └── Objects/            # Movie, User data models
└── wiki/                       # Installation guide + UI screenshots
```

---

## Architecture

### Service Communication
```
React Web / Android App
        ↓ HTTP (port 3000)
   Node.js/Express API (MainApi)
        ↓ TCP socket (port 8080)
   C++ Recommendation Server
        ↓
   MongoDB (port 27017)
```

- The Node.js API connects to the C++ server via `utils/socketClient.js` (TCP).
- React app is built and served as static files by the Node.js server.
- MongoDB uses Mongoose with **numeric auto-increment IDs** (via `counter.js` — not MongoDB ObjectIds).

### Authentication
- JWT tokens issued at login/signup, stored in `localStorage` (web) and `SessionManager` (Android).
- Token extracted from `Authorization: Bearer <token>` header in `routes/auth.js` middleware.
- Users have an `admin` boolean field for role-based access.

---

## Development Setup

### Prerequisites
- Docker and Docker Compose
- Android Studio (for Android development)

### Running All Services
```bash
# Create required config file first
mkdir -p MainApi/config
cat > MainApi/config/.env.prod << EOF
PORT=3000
RECOMMENDATION_IP=recommendation_server
RECOMMENDATION_PORT=8080
CONNECTION_STRING=mongodb://mongo:27017
SECRET=your_jwt_secret
EOF

docker compose up
```

### Running Tests (Integration)
```bash
docker compose run --rm test_case
```
Tests create 100 movies, 100 users, 1 admin user, and 1000 random recommendations.

### Local Backend Development (without Docker)
```bash
cd MainApi
npm install
# Set environment variables manually, then:
node app.js
```

### Local Frontend Development
```bash
cd netflix-web
npm install
npm start  # dev server on port 3000
```

---

## Backend Conventions (MainApi)

### File Layout
- `controllers/` — thin handlers that call services and return HTTP responses
- `services/` — all business logic; services call models and other services
- `models/` — Mongoose schemas only; no logic
- `routes/` — route definitions; `routes/auth.js` exports JWT middleware used by protected routes

### ID Strategy
MongoDB `_id` fields are **Numbers**, not ObjectIds. Auto-increment is handled by `models/counter.js`. Always use the counter when creating new documents:
```js
const counter = await Counter.findByIdAndUpdate(
  { _id: 'modelName' },
  { $inc: { seq: 1 } },
  { new: true, upsert: true }
);
doc._id = counter.seq;
```

### Recommendation System Integration
- `services/recommendation.js` sends commands over TCP to the C++ server.
- `utils/socketClient.js` handles the socket connection — it creates a new connection per request (stateless).
- Commands follow the protocol expected by `RecommendationSystem/src/Menus/SocketMenu`.

### File Uploads
- Images and videos uploaded via `middleware/uploadMiddleware.js` (Multer).
- Files stored at `public/uploads/` and served as static assets.
- The `.gitignore` excludes `public/` — do not rely on committed media files.

### Environment Variables (MainApi/config/.env.prod)
| Variable | Default | Description |
|---|---|---|
| `PORT` | 3000 | API + frontend port |
| `RECOMMENDATION_IP` | recommendation_server | C++ service hostname |
| `RECOMMENDATION_PORT` | 8080 | C++ service port |
| `CONNECTION_STRING` | mongodb://mongo:27017 | MongoDB URI |
| `SECRET` | — | JWT signing secret |

---

## Frontend Conventions (netflix-web)

### Component Structure
```
src/components/
├── Admin/      # Admin panel, category and movie management
├── Home/       # Movie grid, category rows, featured video, movie details modal
├── Login/      # Login and signup forms
├── Utils/      # Top menu, search bar, video player, logo
└── FirstPage/  # Hero landing page
```

- Theme (dark/light) stored in `localStorage` and toggled via React context/state in `App.js`.
- React Router with 7 routes; unauthenticated users redirected to `/`.
- JWT decoded with `jwt-decode` for reading user info client-side.

### API Calls
- Base URL comes from environment or defaults to the same origin (since the API serves the React build).
- No dedicated API client library — use `fetch` directly with `Authorization: Bearer <token>` header.

---

## Android Conventions (netflix-android)

### Architecture: MVVM
- **Activities** (Views) observe LiveData from ViewModels.
- **ViewModels** call Repository-like services.
- **Retrofit** for HTTP; **Room** for local persistence.
- **ExoPlayer** for video playback; **Glide** for image loading.

### Configuration
- Server IP/port configured in `Utils/Constants.java` — must be updated to the host machine's IPv4 address before building.
- `SessionManager.java` manages JWT token and user session in SharedPreferences.

### Minimum SDK
- `minSdk 24` (Android 7.0), `targetSdk 35`, `compileSdk 35`.

---

## Recommendation System (C++)

### Build
```bash
cd RecommendationSystem
cmake -B build && cmake --build build
./build/RecommendationSystem
```
Or via Docker:
```bash
docker compose up recommendation_server
```

### Protocol
The server listens on TCP port 8080 and accepts newline-delimited text commands:
- `POST <userId> <movieId>` — record a watch
- `GET <userId>` — get recommendations
- `PATCH <userId> <movieId>` — update watch record
- `DELETE <userId>` — remove user data

Data is persisted to files via `DataManagement/FilePersistence`.

### Concurrency
Uses a thread pool (`Server/ThreadPoolExecutor`) — one thread per client connection up to pool limit.

---

## Docker Compose Services

| Service | Image | Port | Profile |
|---|---|---|---|
| `recommendation_server` | Built from `RecommendationSystem/Dockerfile` | 8080 | default |
| `app` | Built from `MainApi/Dockerfile` | 3000 | default |
| `mongo` | `mongo` (official) | 27017 | default |
| `test_case` | Built from `MainApi/test/Dockerfile` | — | `test` |

Run tests only: `docker compose --profile test run --rm test_case`

---

## Key Conventions Summary

1. **Numeric IDs**: Always use the counter-based auto-increment for MongoDB `_id`, never rely on ObjectId.
2. **Layered backend**: Controller → Service → Model. No business logic in controllers or models.
3. **JWT everywhere**: All non-public API routes require `Authorization: Bearer <token>`.
4. **Config not committed**: `MainApi/config/.env.prod` must be created manually. Never commit secrets.
5. **React served by Node**: The production React build is copied into `MainApi` during Docker build — do not add a separate frontend server for production.
6. **C++ IPC via TCP**: The Node.js backend communicates with the C++ recommendation system only through TCP sockets — no shared memory or files.
7. **MVVM on Android**: All Android business logic lives in ViewModels; Activities are display-only.
8. **Theme persistence**: Web theme stored in `localStorage`; Android theme uses system dark mode settings.
