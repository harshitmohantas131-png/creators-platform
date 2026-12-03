# Low-Level Design (LLD): CreatorHub

## 1. Document Overview

| Field | Value |
| :--- | :--- |
| **Title** | CreatorHub (Creator's Platform) — Low-Level Design |
| **Version** | 1.0.0 |
| **Status** | Baseline (Reflects Verified Repository State) |
| **Last Updated** | 2026-12-03 |
| **Repository** | `creators-platform` |

### Related Documents
* **Product Requirements Document:** [PRD.md](./PRD.md)
* **High-Level Design:** [HLD.md](./HLD.md)
* **Low-Level Design:** `LLD.md` (this document)

---

## 2. Repository Directory Structure

```text
creators-platform/
├── .env.example
├── .vercel/project.json
├── docker-compose.yml
├── package.json
├── README.md
├── docs/
│   ├── creators-platform.postman_collection.json
│   ├── local-development.postman_environment.json
│   └── POSTMAN_GUIDE.md
├── client/
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── babel.config.js
│   ├── eslint.config.js
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── __mocks__/styleMock.js
│       ├── components/
│       │   ├── CreatePost.jsx          # Unused legacy component
│       │   ├── ImageUpload.jsx
│       │   ├── common/
│       │   │   ├── ConnectionTest.jsx  # Used only by unused Home.jsx
│       │   │   ├── ProtectedRoute.jsx
│       │   │   └── PublicRoute.jsx
│       │   └── layout/
│       │       ├── Footer.jsx          # Unused
│       │       └── Header.jsx
│       ├── context/AuthContext.jsx
│       ├── pages/
│       │   ├── CreatePost.jsx
│       │   ├── Dashboard.jsx
│       │   ├── Home.jsx                # Unused
│       │   ├── Login.jsx
│       │   └── Register.jsx
│       ├── services/
│       │   ├── api.js
│       │   └── socket.js
│       ├── App.jsx
│       ├── App.test.jsx
│       ├── LoginForm.jsx
│       ├── LoginForm.test.jsx
│       ├── main.jsx
│       └── setupTests.js
└── server/
    ├── .env.example
    ├── Dockerfile
    ├── app.js
    ├── server.js
    ├── package.json
    ├── config/
    │   ├── cloudinary.js
    │   └── database.js
    ├── controllers/
    │   ├── authController.js
    │   ├── postController.js
    │   └── userController.js
    ├── middleware/
    │   └── authMiddleware.js           # Unused legacy middleware
    ├── middlewares/
    │   ├── auth.js                     # Active protect middleware
    │   ├── errorMiddleware.js
    │   └── upload.js
    ├── models/
    │   ├── Post.js
    │   ├── User.js
    │   └── userSchema.js               # Unused schema definition
    ├── routes/
    │   ├── authRoutes.js
    │   ├── postRoutes.js
    │   ├── upload.js
    │   └── userRoutes.js
    └── tests/
        └── auth.test.js
```

---

## 3. Frontend Implementation

### 3.1 Application Entry Point
* **`client/src/main.jsx`:** Calls `createRoot(document.getElementById('root')).render(<StrictMode><App /></StrictMode>)` and imports `./index.css`.

### 3.2 React Router Configuration (`client/src/App.jsx`)
`App` wraps `<Header />`, `<Routes>`, and `<ToastContainer position="top-right" reverseOrder={false} />` (`react-toastify`) inside `<BrowserRouter>` and `<AuthProvider>`:

| Path | Guard | Element | Notes |
| :--- | :--- | :--- | :--- |
| `/` | None | `<h1>Home</h1>` | Inline JSX; `pages/Home.jsx` is not mounted |
| `/login` | `PublicRoute` | `<Login />` | Redirects to `/dashboard` if authenticated |
| `/register` | `PublicRoute` | `<Register />` | Redirects to `/dashboard` if authenticated |
| `/dashboard` | `ProtectedRoute` | `<Dashboard />` | Redirects to `/login` if unauthenticated |
| `/create-post` | `ProtectedRoute` | `<CreatePost />` | Redirects to `/login` if unauthenticated |

### 3.3 Pages and Components
* **`Header` (`client/src/components/layout/Header.jsx`):** Uses `useAuth()` (`user`, `logout`, `isAuthenticated`). Renders links to `/`, `/dashboard`, `/create-post`, `Hi, {user.name}`, and **Logout** when authenticated; `/login` and `/register` otherwise.
* **`Login` (`client/src/pages/Login.jsx`):** Renders `LoginForm`. `handleSubmit` sends `POST /api/auth/login` via `api.js` with trimmed lowercase `email` and `password`, calls `login(data.user, data.token)`, displays `toast.success` (`react-toastify`), and navigates to `location.state?.from?.pathname || "/dashboard"`.
* **`Register` (`client/src/pages/Register.jsx`):** Manages `formData` (`name`, `email`, `password`, `confirmPassword`), `errors`, `isLoading`, `successMessage`, `apiError`. Submits via native `fetch("/api/auth/register", ...)` (relying on `vite.config.js` `/api` proxy) and redirects to `/login` after 2000 ms on `response.ok`.
* **`Dashboard` (`client/src/pages/Dashboard.jsx`):**
  * Connects `socket` on mount when `!loading && user`, registers `connect`, `disconnect`, `connect_error`, and `newPost` listeners, and disconnects on unmount.
  * Displays `user.name`, `user.email`, and `new Date(user.createdAt).toLocaleDateString()` (renders `Invalid Date` after `/api/auth/login` because `createdAt` is omitted from login response).
  * Renders static placeholder text: *"This dashboard will show: Your content, Statistics, Create / Edit / Delete actions"*. No posts or analytics are fetched.
* **`pages/CreatePost.jsx`:** Holds `title`, `content`, `uploading`, `coverImageUrl`, `uploadError`, `submitting`. `handleUpload(formData)` posts to `/api/upload` and sets `coverImageUrl = res.data.url`. `handleSubmit` posts `{ title, content, coverImage: coverImageUrl }` to `/api/posts` and navigates to `/dashboard`. Renders `<ImageUpload />` inside its `<form>`.
* **Unused Components:** `client/src/pages/Home.jsx`, `client/src/components/common/ConnectionTest.jsx`, `client/src/components/layout/Footer.jsx`, `client/src/components/CreatePost.jsx`.

### 3.4 `AuthContext` (`client/src/context/AuthContext.jsx`)
* **State:** `user` (`null`), `token` (`null`), `loading` (`true`).
* **Hydration (`useEffect`):** Reads `localStorage.getItem('token')` and `localStorage.getItem('user')`, parses JSON into state (removing both keys on parse error), then sets `loading` to `false`.
* **Methods:**
  * `login(userData, userToken)`: Updates `user`/`token` state and persists `token` and `JSON.stringify(userData)` to `localStorage`.
  * `logout()`: Clears `user`/`token` state, removes `token` and `user` from `localStorage`, and navigates to `/login`.
  * `isAuthenticated()`: Returns `!!user && !!token`.

### 3.5 `ProtectedRoute` and `PublicRoute`
* **`ProtectedRoute` (`client/src/components/common/ProtectedRoute.jsx`):** Returns `"Loading..."` while `loading`; `<Navigate to="/login" replace />` if `!user`; otherwise `children`.
* **`PublicRoute` (`client/src/components/common/PublicRoute.jsx`):** Returns `<p>Loading...</p>` while `loading`; `<Navigate to="/dashboard" replace />` if `user`; otherwise `children`.

### 3.6 Axios API Service (`client/src/services/api.js`)
* **Instance:** `baseURL` resolved from `getViteEnv()?.VITE_API_URL || globalThis.process?.env?.VITE_API_URL || "http://localhost:5000"`, `timeout: 10000`.
* **Request Interceptor:** Reads `localStorage.getItem("token")` and sets `config.headers.Authorization = \`Bearer ${token}\``.
* **Response Interceptor:** On `error.response?.status === 401`, removes `token` and `user` from `localStorage` and sets `window.location.href = "/login"`.

### 3.7 Socket.IO Client Service (`client/src/services/socket.js`)
* Resolves `SOCKET_URL` identically to `api.js`.
* Exports `io(SOCKET_URL, { autoConnect: false, withCredentials: true, auth: { token: localStorage.getItem("token") } })`. Note that `token` is captured once at module load.

### 3.8 Form Handling and Image Upload Components
* **`LoginForm` (`client/src/LoginForm.jsx`):** Controlled `email` and `password` inputs; validates non-empty trimmed `email` and `password` before calling `onSubmit({ email, password })`.
* **`ImageUpload` (`client/src/components/ImageUpload.jsx`):** Validates MIME type (`image/jpeg`, `image/png`, `image/webp`, `image/gif`) and size (`<= 5 * 1024 * 1024`), manages `URL.createObjectURL(file)` preview with `URL.revokeObjectURL` cleanup, and passes `FormData` (`image`) to `onUpload(formData)` inside its own `<form>`.

---

## 4. Backend Implementation

### 4.1 Express Application Initialization (`server/app.js`)
1. Creates `const app = express()`.
2. Applies `cors({ origin: process.env.CLIENT_URL || "http://localhost:5173", credentials: true })`.
3. Applies `express.json()`.
4. Mounts `/api/users` (`userRoutes`), `/api/auth` (`authRoutes`), `/api/posts` (`postRoutes(null)`), `/api/upload` (`uploadRoutes`).
5. Defines `GET /` and `GET /api/health`.
6. Registers `errorHandler` last.

### 4.2 HTTP Server Initialization (`server/server.js`)
1. Imports `app`, `connectDB`, `http.createServer`, `socket.io.Server`, `jsonwebtoken`, `dotenv`.
2. Calls `dotenv.config()` and `connectDB()`.
3. Creates `httpServer = createServer(app)`.
4. **Bug:** Calls `app.use(cors({ origin: process.env.FRONTEND_URL || "http://localhost:5173", ... }))` without importing `cors` in `server.js` (`ReferenceError`).
5. Initializes `io = new Server(httpServer, ...)` with JWT auth middleware and `connection`/`disconnect` handlers.
6. Calls `app.use("/api/posts", postRoutes(io))` (registered *after* `app.js` already mounted `postRoutes(null)` and `errorHandler`).
7. Calls `httpServer.listen(PORT)` (`process.env.PORT || 5000`).

### 4.3 Database Connection (`server/config/database.js`)
* `connectDB()` selects `process.env.NODE_ENV === "test" ? process.env.MONGODB_URI_TEST : process.env.MONGODB_URI` and calls `await mongoose.connect(uri)`. On error, logs and calls `process.exit(1)`.

### 4.4 Routes, Controllers, Middleware & Config
* **Routes:** `authRoutes.js`, `userRoutes.js`, `postRoutes.js` (factory `(io) => router`), `upload.js`.
* **Controllers:** `authController.js` (`registerUser`, `loginUser`), `userController.js` (`registerUser`, `getAllUsers`, `getUserById`, `updateUser`, `deleteUser`), `postController.js` (`createPost`, `getPosts`, `getPostById`, `updatePost`, `deletePost`).
* **Middleware:** `middlewares/auth.js` (`protect` — active), `middleware/authMiddleware.js` (`protect` — unused), `middlewares/upload.js` (Multer), `middlewares/errorMiddleware.js` (`errorHandler`).
* **Config:** `config/database.js`, `config/cloudinary.js` (`cloudinary.v2.config`).

---

## 5. API Specifications

> **Important Mounting Distinction:** `server/app.js` mounts `app.use("/api/posts", postRoutes(null))` before `errorHandler`. When running `server/tests/auth.test.js` (which imports `app.js`), `io` is `null`. When running `server/server.js`, `app.js`'s `postRoutes(null)` is registered first and shadows `server.js`'s later `app.use("/api/posts", postRoutes(io))`.

| Method | Route | Description | Auth | Params / Body | Success Response | Error Responses | File |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/` | Root check | Public | None | `200` `"🔥 ROOT WORKING"` | — | `server/app.js` |
| `GET` | `/api/health` | Health check | Public | None | `200` `{ message, timestamp, database: 'Connected' }` | — | `server/app.js` |
| `POST` | `/api/auth/register` | Register user | Public | Body: `{ name, email, password }` | `201` `{ success: true, message: "User registered successfully" }` | `400` missing fields / user exists; `500` `{ success: false, message: "Server error" }` | `server/routes/authRoutes.js`, `server/controllers/authController.js` |
| `POST` | `/api/auth/login` | Login user | Public | Body: `{ email, password }` | `200` `{ success: true, message: "Login successful", token, user: { id, name, email } }` | `400` missing fields; `401` invalid credentials; `500` server error | `server/routes/authRoutes.js`, `server/controllers/authController.js` |
| `POST` | `/api/users/register` | Register user (DTO + JWT; *double-hashes password*) | Public | Body: `{ name, email, password }` | `201` `{ success: true, message, token, user: { id, name, email, createdAt } }` | `400` missing/duplicate; `500` `{ success: false, message, error }` | `server/routes/userRoutes.js`, `server/controllers/userController.js` |
| `GET` | `/api/users` | List all users | Bearer JWT | None | `200` `{ success: true, count, data: [{ id, name, email, createdAt }] }` | `401` no/invalid token; `500` error | `server/routes/userRoutes.js`, `server/controllers/userController.js` |
| `GET` | `/api/users/:id` | Get user by ID | Bearer JWT | Param: `id` | `200` `{ success: true, data: { id, name, email, createdAt } }` | `401`; `404` not found; `500` error | `server/routes/userRoutes.js`, `server/controllers/userController.js` |
| `PUT` | `/api/users/:id` | Update self user | Bearer JWT | Param: `id`; Body: `{ name?, email? }` | `200` `{ success: true, message: 'User updated', data: UserDTO }` | `401`; `403` `req.user.id !== id`; `404`; `500` | `server/routes/userRoutes.js`, `server/controllers/userController.js` |
| `DELETE` | `/api/users/:id` | Delete self user | Bearer JWT | Param: `id` | `200` `{ success: true, message: 'User deleted successfully' }` | `401`; `403` `req.user.id !== id`; `404`; `500` | `server/routes/userRoutes.js`, `server/controllers/userController.js` |
| `POST` | `/api/posts` | Create post (calls `io.emit("newPost", ...)` if `io` non-null; crashes if `io` is `null`) | Bearer JWT | Body: `{ title, content, category?, status?, coverImage? }` | `201` `{ success: true, message: "Post created successfully", data: post }` | `400` `{ message: "Title and content are required" }`; `401`; `500` (or `ReferenceError` on `err` in catch) | `server/routes/postRoutes.js`, `server/controllers/postController.js` |
| `GET` | `/api/posts` | Get paginated posts of logged-in user | Bearer JWT | Query: `page=1`, `limit=5` | `200` `{ success: true, data: posts, pagination: { page, limit, total, totalPages, hasNextPage, hasPrevPage } }` | `401`; `500` via `errorHandler` | `server/routes/postRoutes.js`, `server/controllers/postController.js` |
| `GET` | `/api/posts/:id` | Get single post (author only) | Bearer JWT | Param: `id` | `200` `{ success: true, data: post }` | `401`; `403` not author; `404` not found; `500` | `server/routes/postRoutes.js`, `server/controllers/postController.js` |
| `PUT` | `/api/posts/:id` | Update post (`title`, `content`, `category`, `status`) | Bearer JWT | Param: `id`; Body: `{ title?, content?, category?, status? }` | `200` `{ success: true, message: "Post updated successfully", data: updated }` | `401`; `403` not author; `404` not found; `500` | `server/routes/postRoutes.js`, `server/controllers/postController.js` |
| `DELETE` | `/api/posts/:id` | Delete post | Bearer JWT | Param: `id` | `200` `{ success: true, message: "Post deleted successfully" }` | `401`; `403` not author; `404` not found; `500` | `server/routes/postRoutes.js`, `server/controllers/postController.js` |
| `POST` | `/api/upload` | Upload image to Cloudinary | Bearer JWT | `multipart/form-data` field `image` | `200` `{ success: true, url: result.secure_url, publicId: result.public_id }` | `400` no file / `LIMIT_FILE_SIZE` / invalid MIME; `401`; `500` Cloudinary error | `server/routes/upload.js`, `server/middlewares/upload.js` |

---

## 6. MongoDB Schema Definitions

### 6.1 `User` (`server/models/User.js`, collection `users`)
* **Purpose:** Stores registered creator accounts and hashed credentials.
* **Fields:**
  * `name`: `String`, `required: true`
  * `email`: `String`, `required: true`, `unique: true`, `lowercase: true`
  * `password`: `String`, `required: true`, `select: false`
* **Timestamps:** `{ timestamps: true }` (`createdAt`, `updatedAt`)
* **Indexes / Uniqueness:** `email` unique index.
* **Hooks / Methods:** `pre("save")` hashes `this.password` with `bcrypt.genSalt(10)` when `isModified("password")`; `comparePassword(enteredPassword)` runs `bcrypt.compare`.
* **Unused Schema:** `server/models/userSchema.js` defines `name` (`minlength: 2`, `maxlength: 50`, `trim: true`), `email` (`match` regex, `index: true`, `trim: true`), and `password` (`minlength: 6`), but is not imported by `User.js`.

### 6.2 `Post` (`server/models/Post.js`, collection `posts`)
* **Purpose:** Stores creator-authored posts and optional cover image URLs.
* **Fields:**
  * `title`: `String`, `required: true`, `trim: true`
  * `content`: `String`, `required: true`
  * `author`: `mongoose.Schema.Types.ObjectId`, `ref: "User"`, `required: true`
  * `category`: `String`, `default: "General"`
  * `status`: `String`, `enum: ["draft", "published"]`, `default: "draft"`
  * `coverImage`: `String`, `default: null`
* **Timestamps:** `{ timestamps: true }` (`createdAt`, `updatedAt`)
* **Indexes:** Default `_id` index only.

---

## 7. Authentication and Authorization Implementation

* **Password Hashing:** `User.js` `pre("save")` generates a 10-round salt and hashes `password`. `authController.registerUser` passes plaintext `password` to `User.create`, hashing once. Conversely, `userController.registerUser` hashes `password` manually *and* calls `User.create`, causing double-hashing.
* **JWT Signing:** `jwt.sign({ userId: user._id }, process.env.JWT_SECRET, { expiresIn: "7d" })`.
* **Request Middleware (`server/middlewares/auth.js`):** Checks `req.headers.authorization?.startsWith("Bearer")`, extracts token, calls `jwt.verify(token, process.env.JWT_SECRET)`, queries `User.findById(decoded.userId).select("-password")`, and assigns `req.user`. Returns `401` on missing token, missing user, or verification error. (Legacy `server/middleware/authMiddleware.js` assigns `req.user = decoded` directly and is unused.)

```mermaid
sequenceDiagram
    participant U as User (Login.jsx)
    participant API as axios (api.js)
    participant Auth as authController.loginUser
    participant DB as MongoDB (User)
    participant Ctx as AuthContext

    U->>API: Submit email & password
    API->>Auth: POST /api/auth/login
    Auth->>DB: User.findOne({email}).select("+password")
    DB-->>Auth: User document
    Auth->>Auth: bcrypt.compare(password, user.password)
    Auth->>Auth: jwt.sign({userId}, JWT_SECRET, "7d")
    Auth-->>API: 200 {success, token, user: {id, name, email}}
    API-->>U: Response data
    U->>Ctx: login(data.user, data.token)
    Ctx->>Ctx: Save token & user to localStorage
```

---

## 8. User Management Implementation

Implemented in `server/controllers/userController.js` and `server/routes/userRoutes.js`:
* `userToDTO(user)` maps `{ id: user._id, name: user.name, email: user.email, createdAt: user.createdAt }`.
* `getAllUsers`: Queries `User.find().select('-password')` and returns `count` + `data`.
* `getUserById`: Queries `User.findById(req.params.id).select('-password')`, returning `404` if null.
* `updateUser`: Enforces `req.user.id !== id` (`403`), updates `name` and/or `email` if truthy, calls `await user.save()`.
* `deleteUser`: Enforces `req.user.id !== id` (`403`), calls `User.findByIdAndDelete(id)`, returns `404` if null.

---

## 9. Post CRUD Implementation

Implemented in `server/controllers/postController.js` and `server/routes/postRoutes.js`:
* `createPost(req, res, io)`: Validates `title` and `content`, creates `Post` with `author: req.user._id`, calls `io.emit("newPost", ...)` (without null-check on `io`), and returns `201`. In `catch (error)`, logs `err` (undefined `ReferenceError`).
* `getPosts`: Queries `Post.find({ author: req.user._id }).sort({ createdAt: -1 }).skip(skip).limit(limit)`.
* `getPostById`, `updatePost`, `deletePost`: Fetch `Post.findById(req.params.id)`, return `404` via `next(error)` if missing, check `post.author.toString() !== req.user._id.toString()` (`403` via `next(error)`). `updatePost` updates `title`, `content`, `category`, `status` (does not update `coverImage`). `deletePost` calls `await post.deleteOne()`.

```mermaid
sequenceDiagram
    participant U as User (CreatePost.jsx)
    participant API as axios (api.js)
    participant MW as protect (auth.js)
    participant Ctrl as postController.createPost
    participant DB as MongoDB (Post)

    U->>API: POST /api/posts {title, content, coverImage}
    API->>MW: Attach Bearer token
    MW->>MW: Verify JWT & load req.user
    MW->>Ctrl: next()
    Ctrl->>DB: Post.create({..., author: req.user._id})
    DB-->>Ctrl: Saved Post
    Ctrl-->>API: 201 {success: true, data: post}
    API-->>U: Navigate to /dashboard
```

```mermaid
sequenceDiagram
    participant Client as Authenticated Client
    participant MW as protect (auth.js)
    participant Ctrl as postController (updatePost / deletePost)
    participant DB as MongoDB (Post)

    Client->>MW: PUT or DELETE /api/posts/:id (Bearer JWT)
    MW->>Ctrl: req.user populated
    Ctrl->>DB: Post.findById(req.params.id)
    DB-->>Ctrl: post (or null -> 404)
    Ctrl->>Ctrl: Check post.author.toString() === req.user._id.toString()
    alt Not Author
        Ctrl-->>Client: 403 Not authorized
    else Is Author
        Ctrl->>DB: post.save() or post.deleteOne()
        DB-->>Ctrl: Result
        Ctrl-->>Client: 200 {success: true, ...}
    end
```

---

## 10. Pagination Implementation

In `postController.getPosts`:
* `const page = parseInt(req.query.page) || 1;`
* `const limit = parseInt(req.query.limit) || 5;`
* `const skip = (page - 1) * limit;`
* Runs `Post.find({ author: req.user._id }).sort({ createdAt: -1 }).skip(skip).limit(limit)` and `Post.countDocuments({ author: req.user._id })`.
* Computes `totalPages = Math.ceil(total / limit)`, `hasNextPage = page < totalPages`, `hasPrevPage = page > 1`.

---

## 11. Image Upload Implementation

* **Multer (`server/middlewares/upload.js`):** `multer.memoryStorage()`, `limits: { fileSize: 5 * 1024 * 1024 }`, `fileFilter` allowing `image/jpeg`, `image/png`, `image/webp`, `image/gif`.
* **Cloudinary (`server/routes/upload.js`, `server/config/cloudinary.js`):** `uploadToCloudinary(buffer)` wraps `cloudinary.uploader.upload_stream({ folder: "creator-platform" })` in a Promise and calls `stream.end(buffer)`. Route `POST /api/upload` runs `protect`, `upload.single("image")`, checks `req.file`, uploads buffer, and returns `{ success: true, url: result.secure_url, publicId: result.public_id }`. Router-level error middleware handles `LIMIT_FILE_SIZE` (`400`) and other Multer errors (`400`).

```mermaid
sequenceDiagram
    participant U as User (ImageUpload.jsx)
    participant Page as CreatePost.jsx
    participant API as axios (api.js)
    participant Multer as upload.single("image")
    participant Cloud as Cloudinary

    U->>U: Validate MIME & <= 5MB, create preview URL
    U->>Page: onUpload(formData)
    Page->>API: POST /api/upload (multipart/form-data + Bearer JWT)
    API->>Multer: Buffer file in memory
    Multer->>Cloud: upload_stream({folder: "creator-platform"})
    Cloud-->>API: {secure_url, public_id}
    API-->>Page: 200 {success: true, url, publicId}
    Page->>Page: setCoverImageUrl(res.data.url)
```

---

## 12. Socket.IO Implementation

* **Server (`server/server.js`):** `io` is created with `new Server(httpServer, { cors: { origin: process.env.CLIENT_URL || "http://localhost:5173", methods: ["GET", "POST"], credentials: true } })`.
* **Handshake Auth:** `io.use` checks `socket.handshake.auth.token`, verifies via `jwt.verify(token, process.env.JWT_SECRET)`, sets `socket.data.user = decoded`, or calls `next(new Error(...))`.
* **Emission & Listener:** `createPost` calls `io.emit("newPost", { message: \`New post created by ${req.user.name}\`, post: { _id: post._id, title: post.title } })`. `Dashboard.jsx` calls `socket.connect()`, listens on `"newPost"` to call `react-hot-toast` `toast.success(data.message)`, and cleans up listeners + calls `socket.disconnect()` on unmount.

```mermaid
sequenceDiagram
    participant Dash as Dashboard.jsx (socket.js)
    participant IO as Socket.IO Server (server.js)
    participant Ctrl as postController.createPost

    Dash->>IO: connect() with handshake.auth.token
    IO->>IO: io.use() jwt.verify(token, JWT_SECRET)
    IO-->>Dash: connection established
    Ctrl->>IO: io.emit("newPost", {message, post})
    IO-->>Dash: "newPost" event
    Dash->>Dash: toast.success(data.message) (react-hot-toast)
```

---

## 13. Error Handling

* **Global Express Handler (`server/middlewares/errorMiddleware.js`):** Logs `err.message`, uses `err.statusCode || 500`, responds `{ success: false, message: err.message || "Server Error" }`. Used by `getPosts`, `getPostById`, `updatePost`, `deletePost` via `next(error)`.
* **Direct Controller Responses:** `authController`, `userController`, and `createPost` return JSON errors directly via `res.status(...).json(...)`.
* **Multer Error Middleware (`server/routes/upload.js`):** Catches `LIMIT_FILE_SIZE` (`400`, `"File too large (max 5MB)"`) and other Multer errors (`400`).
* **Frontend Global `401` (`client/src/services/api.js`):** Clears `token` and `user` from `localStorage` and navigates to `/login`.

---

## 14. Validation Rules

| Target | Client-Side Rules | Server-Side Rules |
| :--- | :--- | :--- |
| **Registration** | `Register.jsx`: `name` non-empty, `email` regex `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`, `password.length >= 6`, `password === confirmPassword`. | `authController` / `userController`: truthy `name`, `email`, `password`; unique `email`. `User.js`: required `name`, `email`, `password`. |
| **Login** | `LoginForm.jsx`: non-empty trimmed `email` and `password`. | `authController`: truthy `email` and `password`; `bcrypt.compare` match. |
| **Post** | `CreatePost.jsx`: truthy `title` and `content`. | `postController`: truthy `title` and `content`. `Post.js`: required `title` (trimmed), `content`, `author`; `status` enum `["draft", "published"]`. |
| **Image Upload** | `ImageUpload.jsx`: MIME in `jpeg/png/webp/gif`, size `<= 5 MB`. | `middlewares/upload.js`: MIME in `jpeg/png/webp/gif`, `fileSize <= 5 MB`. |

---

## 15. Environment Configuration

| Variable | Defined In | Used In | Notes / Inconsistencies |
| :--- | :--- | :--- | :--- |
| `PORT` | `.env.example` | `server/server.js` | Defaults to `5000` (mapped `5001:5000` in `docker-compose.yml`). |
| `MONGODB_URI` / `MONGODB_URI_TEST` | `.env.example`, `server/.env.example` | `server/config/database.js` | `README.md` inconsistently documents `MONGO_URI`. |
| `JWT_SECRET` | `.env.example`, `server/.env.example`, `README.md` | `authController.js`, `userController.js`, `middlewares/auth.js`, `middleware/authMiddleware.js`, `server.js` | Required for signing and verifying JWTs. |
| `JWT_EXPIRE` | Not in `.env.example` | `userController.js` | Defaults to `'7d'` (`authController.js` hardcodes `"7d"`). |
| `CLIENT_URL` | `.env.example` | `server/app.js`, `server/server.js` (Socket.IO) | Defaults to `http://localhost:5173`. |
| `FRONTEND_URL` | Not in `.env.example` | `server/server.js` (line 20) | Inconsistent name in `server.js` `app.use(cors(...))`. |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | `.env.example`, `server/.env.example` | `server/config/cloudinary.js` | Evaluated at ESM import time before `dotenv.config()` runs in `server.js`. |
| `VITE_API_URL` | — | `client/src/services/api.js`, `client/src/services/socket.js` | Defaults to `"http://localhost:5000"`. |

---

## 16. Testing Architecture

* **Backend (`server/tests/auth.test.js`):**
  * **Runner:** `node --experimental-vm-modules node_modules/jest/bin/jest.js` (`testEnvironment: "node"`).
  * **Setup:** Sets `NODE_ENV = "test"`, calls `connectDB()`, clears `User.deleteMany()` in `afterEach`, closes Mongoose connection in `afterAll`.
  * **Coverage (5 cases):** Supertest against `app.js` for `POST /api/auth/register` (`201`, duplicate `400`, missing fields `400`) and `POST /api/auth/login` (`200` + `token`, wrong password `401`).
* **Frontend (`client/src/App.test.jsx`, `client/src/LoginForm.test.jsx`):**
  * **Runner:** Jest `^30.3.0` (`testEnvironment: "jsdom"`, `babel-jest`, `setupFilesAfterEnv: ["<rootDir>/src/setupTests.js"]`, CSS mocked via `src/__mocks__/styleMock.js`).
  * **Coverage (4 cases):** `App.test.jsx` renders `<App />` and asserts `/home/i` heading; `LoginForm.test.jsx` tests input typing, `onSubmit` payload, and empty-field validation alert.

---

## 17. Known Limitations and Technical Debt

1. **`Dashboard.jsx` Placeholder Analytics & Post UI:** The dashboard displays only static placeholder text (`Your content`, `Statistics`, `Create / Edit / Delete actions`) and does not call `GET /api/posts`, `PUT /api/posts/:id`, or `DELETE /api/posts/:id`. `user.createdAt` is `undefined` after `/api/auth/login`, producing `Invalid Date`.
2. **`server/server.js` Startup & Route Shadowing:** Missing `import cors from 'cors'` throws `ReferenceError` on line 19; `app.js` mounts `postRoutes(null)` before `server.js` mounts `postRoutes(io)`, shadowing Socket.IO injection.
3. **`postController.createPost` Defects:** Unconditional `io.emit(...)` throws when `io` is `null`; `catch (error)` calls `console.error(err)` (`ReferenceError`).
4. **Double Password Hashing:** `POST /api/users/register` hashes passwords before `User.create`, triggering `User.js` `pre("save")` a second time.
5. **Toast Library Split:** `App.jsx` mounts `react-toastify`'s `<ToastContainer />`, while `Dashboard.jsx` calls `react-hot-toast` with no `<Toaster />`.
6. **Stale Socket Token:** `client/src/services/socket.js` reads `localStorage.getItem("token")` once at module load rather than on connect.
7. **Nested `<form>`:** `pages/CreatePost.jsx` nests `ImageUpload`'s `<form>` inside its own `<form>`.
8. **Unused / Stubbed Files:** `server/middleware/authMiddleware.js`, `server/models/userSchema.js`, `client/src/components/CreatePost.jsx`, `client/src/pages/Home.jsx`, `client/src/components/layout/Footer.jsx`, and empty Postman stubs in `docs/creators-platform.postman_collection.json`.
9. **Production Proxy Gap:** `Register.jsx` calls `fetch("/api/auth/register")`, which has no `/api` proxy in `client/nginx.conf`.

---

## 18. Related Documents

* **Product Requirements Document:** [PRD.md](./PRD.md)
* **High-Level Design:** [HLD.md](./HLD.md)
