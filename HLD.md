# High-Level Design (HLD): CreatorHub

## 1. Document Overview and Metadata

| Field | Value |
| :--- | :--- |
| **Title** | CreatorHub (Creator's Platform) — High-Level Design |
| **Version** | 1.0.0 |
| **Status** | Baseline (Reflects Verified Repository State) |
| **Last Updated** | 2026-12-03 |
| **Repository** | `creators-platform` |

### Navigation
* **Product Requirements Document:** [PRD.md](./PRD.md)
* **High-Level Design:** `HLD.md` (this document)
* **Low-Level Design:** [LLD.md](./LLD.md)

---

## 2. System Introduction

**CreatorHub** is a full-stack MERN (MongoDB, Express, React, Node.js) web application enabling creators to register accounts, authenticate via JSON Web Tokens (JWT), upload cover images to Cloudinary, and manage authored posts (`draft` or `published`) with real-time Socket.IO event notifications.

---

## 3. Architecture Goals and Design Principles

| Goal / Principle | Implementation Approach in Codebase | Source Reference |
| :--- | :--- | :--- |
| **Separation of Concerns** | Backend separates `config/`, `models/`, `middlewares/`, `controllers/`, and `routes/`. Frontend separates `pages/`, `components/`, `context/`, and `services/`. | `server/`, `client/src/` |
| **Testability via App/Server Split** | Express app definition (`server/app.js`) is decoupled from HTTP/Socket.IO bootstrap (`server/server.js`) so Supertest can import `app` without binding a port. | `server/app.js`, `server/server.js`, `server/tests/auth.test.js` |
| **Stateless API Authentication** | JWT Bearer tokens (`{ userId }`, 7-day expiry) eliminate server-side session storage for REST endpoints. | `server/controllers/authController.js`, `server/middlewares/auth.js` |
| **Stateless Media Buffering** | Multer `memoryStorage` streams uploaded images directly to Cloudinary without writing files to container disk. | `server/middlewares/upload.js`, `server/routes/upload.js` |
| **Author-Scoped Data Isolation** | Post queries and mutations enforce `author === req.user._id` at the controller level. | `server/controllers/postController.js` |

---

## 4. Technology Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend UI** | React `^19.2.0`, React Router DOM `^7.13.1` | SPA rendering, client-side routing, route guards |
| **Frontend HTTP & WS** | Axios `^1.13.6`, Socket.IO Client `^4.8.3` | REST API client with interceptors, WebSocket client |
| **Frontend Notifications** | `react-toastify ^11.0.5`, `react-hot-toast ^2.6.0` | Toast feedback (`ToastContainer` mounted for `react-toastify`) |
| **Frontend Build / Serve** | Vite `^7.3.1`, Nginx (`nginx:alpine`) | Dev server + `/api` proxy; production static serving |
| **Backend Runtime** | Node.js (ESM), Express `^5.2.1` | REST API routing, middleware pipeline |
| **Database & ODM** | MongoDB, Mongoose `^9.2.4` | Document persistence (`User`, `Post`) and schema hooks |
| **Security & Auth** | `bcrypt ^6.0.0`, `jsonwebtoken ^9.0.3`, `cors ^2.8.6` | Password hashing, JWT signing/verification, CORS |
| **Media Upload** | `multer ^2.1.1`, `cloudinary ^2.9.0` | Multipart memory buffering and cloud image storage |
| **Real-Time** | `socket.io ^4.8.3` | Authenticated WebSocket connections and `newPost` broadcasts |
| **Containers** | Docker, Docker Compose `3.8` | Multi-container orchestration (`mongo`, `server`, `client`) |

---

## 5. Overall Architecture

CreatorHub follows a **three-tier client-server architecture** (React SPA → Express/Socket.IO monolith → MongoDB) with an external cloud media integration (Cloudinary).

```mermaid
flowchart LR
    User["Creator (Browser)"]
    Client["React SPA (Vite / Nginx)"]
    API["Express REST API & Socket.IO Server (Node.js)"]
    DB[("MongoDB")]
    Cloud["Cloudinary Object Storage"]

    User -->|HTTP / UI| Client
    Client -->|REST JSON + Bearer JWT| API
    Client <-->|WebSocket + Auth Token| API
    API -->|Mongoose ODM| DB
    API -->|Upload Stream| Cloud
    Cloud -->|secure_url| API
```

---

## 6. System Context

| Actor / External System | Interaction with CreatorHub |
| :--- | :--- |
| **Creator (Authenticated User)** | Interacts with the React SPA to register, log in, upload cover images, create posts, and receive real-time `newPost` notifications. |
| **MongoDB** | Stores `User` and `Post` collections (`MONGODB_URI` in dev/prod, `MONGODB_URI_TEST` in test). |
| **Cloudinary** | Receives buffered image streams via `cloudinary.uploader.upload_stream` into the `creator-platform` folder and returns HTTPS `secure_url` and `public_id`. |

---

## 7. Frontend Architecture

* **Routing & Guards (`client/src/App.jsx`):** Uses `BrowserRouter` with `PublicRoute` (redirects authenticated users to `/dashboard`) for `/login` and `/register`, and `ProtectedRoute` (redirects unauthenticated users to `/login`) for `/dashboard` and `/create-post`. Route `/` currently renders `<h1>Home</h1>` (`client/src/pages/Home.jsx` and `client/src/components/layout/Footer.jsx` are unused).
* **Authentication State (`client/src/context/AuthContext.jsx`):** Holds `user`, `token`, and `loading`, hydrating from `localStorage` on mount and exposing `login()`, `logout()`, and `isAuthenticated()`.
* **HTTP Client (`client/src/services/api.js`):** Configures Axios with `baseURL` (`VITE_API_URL || "http://localhost:5000"`), `10s` timeout, a request interceptor injecting `Authorization: Bearer <token>`, and a response interceptor clearing `localStorage` and redirecting to `/login` on `401`.
* **WebSocket Client (`client/src/services/socket.js`):** Creates a singleton `socket.io-client` instance with `autoConnect: false` and `auth: { token: localStorage.getItem("token") }`.
* **Pages & Components:**
  * `Login.jsx` + `LoginForm.jsx` (uses `api.js` and `react-toastify`).
  * `Register.jsx` (uses native `fetch("/api/auth/register")`, relying on Vite's `/api` proxy).
  * `Dashboard.jsx` (displays user info, connects Socket.IO, listens for `newPost`, and renders static placeholder text for content/stats).
  * `pages/CreatePost.jsx` + `components/ImageUpload.jsx` (uploads image to `/api/upload`, then submits post to `/api/posts`).

---

## 8. Backend Architecture

The backend is split into two entry modules:

* **Express Application (`server/app.js`):** Registers `cors` (`origin: process.env.CLIENT_URL || "http://localhost:5173"`), `express.json()`, `/api/users`, `/api/auth`, `/api/posts` (mounted as `postRoutes(null)`), `/api/upload`, `/` (`GET`), `/api/health` (`GET`), and `errorHandler` last.
* **HTTP & Socket.IO Server (`server/server.js`):** Loads `dotenv.config()`, connects MongoDB via `connectDB()`, wraps `app` in `http.createServer(app)`, initializes Socket.IO (`io`), attempts to re-apply `cors` and `postRoutes(io)` on `app`, and listens on `PORT || 5000`.

### Socket.IO Route-Injection Distinction (`app.js` vs `server.js`)
`server/routes/postRoutes.js` exports a factory function `postRoutes(io)` so `createPost(req, res, io)` can emit `newPost` events when running under `server.js`, while `app.js` passes `null` (`postRoutes(null)`) for standalone/test usage. However, because `app.js` already mounts `postRoutes(null)` and `errorHandler` before `server.js` calls `app.use("/api/posts", postRoutes(io))`, Express matches the `app.js` mount first in runtime execution.

---

## 9. Database Architecture

MongoDB is accessed via Mongoose (`server/config/database.js`), selecting `MONGODB_URI_TEST` when `NODE_ENV === "test"` and `MONGODB_URI` otherwise.

| Collection / Model | Key Fields & Defaults | Relationships & Indexes | Source |
| :--- | :--- | :--- | :--- |
| **User** (`users`) | `name` (String, req), `email` (String, req, lowercase), `password` (String, req, `select: false`), `timestamps` | `email` has `unique: true` | `server/models/User.js` |
| **Post** (`posts`) | `title` (String, req, trim), `content` (String, req), `category` (String, default `"General"`), `status` (`"draft"` \| `"published"`, default `"draft"`), `coverImage` (String \| null), `timestamps` | `author`: `ObjectId` ref `"User"`, required | `server/models/Post.js` |

*(Note: `server/models/userSchema.js` exists in the repository with stricter validation rules but is not imported by `User.js`.)*

---

## 10. Authentication and Authorization Architecture

```mermaid
sequenceDiagram
    participant U as User (React)
    participant AuthC as AuthContext / Axios
    participant API as Express (/api/auth)
    participant MW as protect (middlewares/auth.js)
    participant DB as MongoDB (User)

    U->>API: POST /api/auth/register {name, email, password}
    API->>DB: User.create (pre-save bcrypt hash, 10 rounds)
    DB-->>API: Saved User
    API-->>U: 201 Created

    U->>API: POST /api/auth/login {email, password}
    API->>DB: User.findOne({email}).select("+password")
    DB-->>API: User with password hash
    API->>API: bcrypt.compare(password, user.password)
    API->>API: jwt.sign({userId}, JWT_SECRET, 7d)
    API-->>AuthC: 200 {token, user}
    AuthC->>AuthC: Store token & user in localStorage

    U->>AuthC: Protected Request
    AuthC->>MW: Request + Authorization: Bearer <token>
    MW->>MW: jwt.verify(token, JWT_SECRET)
    MW->>DB: User.findById(decoded.userId).select("-password")
    DB-->>MW: req.user
    MW->>API: next() (or 401 if invalid/missing)
```

* **Route Authorization:** `middlewares/auth.js` (`protect`) guards `/api/users/*` (except `/register`), `/api/posts/*`, and `/api/upload`.
* **Ownership Enforcement:** `userController` (`updateUser`, `deleteUser`) enforces `req.user.id === req.params.id`; `postController` (`getPostById`, `updatePost`, `deletePost`) enforces `post.author.toString() === req.user._id.toString()` (`403 Forbidden` otherwise).

---

## 11. REST API Communication

* **Base Routes:** `/api/auth`, `/api/users`, `/api/posts`, `/api/upload`, `/api/health`, `/`.
* **Protocol & Format:** JSON request/response bodies (`express.json()`), except `POST /api/upload` which uses `multipart/form-data`.
* **CORS:** Configured in `server/app.js` for `process.env.CLIENT_URL || "http://localhost:5173"` with `credentials: true`.
* **Pagination:** `GET /api/posts` accepts `page` (default `1`) and `limit` (default `5`), returning `{ success, data, pagination: { page, limit, total, totalPages, hasNextPage, hasPrevPage } }`.

---

## 12. Real-Time Communication using Socket.IO

* **Server Setup (`server/server.js`):** Socket.IO attaches to `httpServer` with CORS (`origin: process.env.CLIENT_URL || "http://localhost:5173"`).
* **Handshake Auth:** `io.use` extracts `socket.handshake.auth.token`, verifies it via `jwt.verify(token, process.env.JWT_SECRET)`, and populates `socket.data.user = decoded`.
* **Event Flow:** `createPost` is designed to call `io.emit("newPost", { message, post: { _id, title } })`. `Dashboard.jsx` connects on mount when authenticated and listens for `newPost` to trigger a toast notification.

---

## 13. Image Upload Architecture using Multer and Cloudinary

```mermaid
flowchart LR
    File["User Selects Image (JPEG/PNG/WEBP/GIF, max 5MB)"]
    UI["ImageUpload.jsx (Client Validation + Preview)"]
    API["POST /api/upload (protect middleware)"]
    Multer["Multer memoryStorage (5MB + MIME filter)"]
    Cloud["Cloudinary upload_stream (folder: creator-platform)"]
    Post["CreatePost.jsx -> POST /api/posts {coverImage: url}"]

    File --> UI --> API --> Multer --> Cloud -->|secure_url + public_id| UI --> Post
```

* **Client (`client/src/components/ImageUpload.jsx`):** Validates file type and `5 MB` limit, generates a `URL.createObjectURL` preview, and emits `FormData` (`image`).
* **Server (`server/middlewares/upload.js`, `server/routes/upload.js`):** Buffers the image in RAM (`multer.memoryStorage()`), streams it to Cloudinary (`server/config/cloudinary.js`), and returns `{ success: true, url, publicId }`.

---

## 14. Main Data Flows

### Post Creation Flow

```mermaid
sequenceDiagram
    participant U as Authenticated User
    participant React as CreatePost.jsx
    participant AuthMW as protect (auth.js)
    participant PostCtrl as postController.createPost
    participant DB as MongoDB (Post)
    participant IO as Socket.IO (io)

    U->>React: Submit title, content, coverImageUrl
    React->>AuthMW: POST /api/posts (Bearer JWT)
    AuthMW->>PostCtrl: req.user populated
    PostCtrl->>DB: Post.create({title, content, coverImage, author})
    DB-->>PostCtrl: Created Post
    PostCtrl->>IO: io.emit("newPost", {message, post})
    PostCtrl-->>React: 201 {success: true, data: post}
    React-->>U: Toast + redirect to /dashboard
```

*(Note: Due to the current route-mounting order in `app.js`/`server.js`, `io` is `null` at runtime unless fixed; see Section 19.)*

---

## 15. Deployment Architecture

```mermaid
flowchart TB
    Host["Docker Host"]
    subgraph Compose["Docker Compose Network (docker-compose.yml)"]
        Client["client container (nginx:alpine, port 3000 -> 80)"]
        Server["server container (node:18-alpine, port 5001 -> 5000)"]
        Mongo[("mongo container (mongo:latest, port 27018 -> 27017)")]
        Vol[("mongo-data volume (/data/db)")]
    end

    Host -->|HTTP :3000| Client
    Host -->|HTTP/WS :5001| Server
    Server -->|MONGODB_URI| Mongo
    Mongo --- Vol
```

* **Client Container (`client/Dockerfile`, `client/nginx.conf`):** Multi-stage build (`node:20-alpine` builds Vite `dist/` → `nginx:alpine` serves SPA with `try_files $uri $uri/ /index.html`, gzip, and 1-year static asset caching). `nginx.conf` does not proxy `/api`.
* **Server Container (`server/Dockerfile`):** `node:18-alpine`, `npm ci`, `EXPOSE 5000`, `CMD ["node", "server.js"]`, configured via `./server/.env` in `docker-compose.yml`.
* **Vercel:** `.vercel/project.json` links the repository to a Vercel project.

---

## 16. Security Considerations

* **Implemented Controls:** `bcrypt` password hashing (10 rounds), `select: false` on `User.password`, JWT verification on protected routes and Socket.IO handshakes, author/self ownership checks (`403`), Multer file size (`5 MB`) and MIME type restrictions, and CORS origin restriction.
* **Observed Gaps:**
  * `POST /api/users/register` (`userController.js`) double-hashes passwords.
  * `User.js` lacks the email regex and length constraints present in the unused `userSchema.js`.
  * `getPosts` does not clamp `page` or `limit` query values.
  * No rate limiting or security header middleware (e.g., `helmet`) is configured.

---

## 17. Error Handling and Reliability

* **Backend:** `server/middlewares/errorMiddleware.js` formats errors passed via `next(error)` as `{ success: false, message }` with `err.statusCode || 500`. `routes/upload.js` includes a dedicated Multer error handler for `LIMIT_FILE_SIZE` (`400`). `database.js` terminates the process (`process.exit(1)`) on connection failure.
* **Frontend:** `services/api.js` intercepts `401` responses globally to clear `localStorage` and redirect to `/login`. Forms display inline validation errors and toast notifications.

---

## 18. Scalability and Performance Considerations

* **Current Strengths:** Paginated `GET /api/posts` queries (`skip`/`limit` + `countDocuments`), stateless JWT REST auth, direct-to-Cloudinary memory streaming (no local disk state), and Nginx gzip + immutable asset caching.
* **Current Bottlenecks:** Single-process in-memory Socket.IO (no horizontal pub/sub adapter), `MemoryStorage` buffering up to `5 MB` per concurrent upload in Node heap, and lack of compound MongoDB index on `{ author: 1, createdAt: -1 }` for `Post`.

---

## 19. Current Architectural Limitations

1. **`server/server.js` Startup Crash:** Calls `app.use(cors(...))` at line 19 without importing `cors` (`ReferenceError: cors is not defined`).
2. **Socket.IO Shadowing & Null Dereference:** `app.js` mounts `postRoutes(null)` before `errorHandler`, shadowing `postRoutes(io)` in `server.js`. `postController.createPost` calls `io.emit(...)` without a null-check and logs `err` (undefined) in its `catch (error)` block.
3. **ESM `dotenv.config()` Hoisting:** `server/server.js` imports `app.js` (which loads `cloudinary.js`) before `dotenv.config()` runs, so `CLOUDINARY_*` variables may be `undefined` at config time unless pre-injected by the OS/Docker.
4. **Environment Variable Naming Inconsistencies:**
   * `README.md` documents `MONGO_URI`, whereas `database.js` and `.env.example` use `MONGODB_URI` (and `MONGODB_URI_TEST`).
   * `server.js` line 20 uses `FRONTEND_URL`, whereas `app.js` line 14, `server.js` line 27 (Socket.IO), and `.env.example` use `CLIENT_URL`.
5. **Frontend Integration Gaps:** `Dashboard.jsx` does not fetch/display posts and uses `react-hot-toast` without `<Toaster />` (while `App.jsx` mounts `react-toastify`). `Register.jsx` uses `fetch("/api/auth/register")` (fails without Vite proxy under `nginx.conf`). `socket.js` caches `localStorage.getItem("token")` at module load. `pages/CreatePost.jsx` nests `ImageUpload`'s `<form>` inside its own `<form>`.

---

## 20. Future Architectural Improvements

*(Proposed; not currently implemented.)*

1. **Fix `app.js` / `server.js` Bootstrap:** Remove duplicate `cors` and `postRoutes(null)` shadowing (e.g., pass `io` via `app.set("io", io)` or factory function), and load `dotenv/config` as the first import in `server.js`.
2. **Unified API & Reverse Proxy:** Standardize `Register.jsx` on `api.js` and add `/api` and `/socket.io` proxy blocks to `client/nginx.conf`.
3. **MongoDB Indexing:** Add `{ author: 1, createdAt: -1 }` index on `Post` for paginated creator queries.
4. **Cloudinary Cleanup:** Store `coverImagePublicId` on `Post` and delete assets on post deletion/replacement.

---

## 21. References

* **Product Requirements Document:** [PRD.md](./PRD.md)
* **Low-Level Design:** [LLD.md](./LLD.md)
