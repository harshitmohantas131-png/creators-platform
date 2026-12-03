# Product Requirements Document (PRD): CreatorHub

## 1. Document Control

| Field | Value |
| :--- | :--- |
| **Title** | CreatorHub (Creator's Platform) — Product Requirements Document |
| **Version** | 1.0.0 |
| **Status** | Baseline (Reflects Verified Repository State) |
| **Last Updated** | 2026-12-03 |
| **Repository** | `creators-platform` |

### Related Documentation

* **Product Requirements Document:** `PRD.md` (this document)
* **High-Level Design:** [HLD.md](./HLD.md)
* **Low-Level Design:** [LLD.md](./LLD.md)

---

## 2. Product Overview & Vision

### 2.1 Product Vision

**CreatorHub** (also referred to as **Creator's Platform**) is a creator-oriented content management platform built on the MERN stack (MongoDB, Express, React, Node.js). It is designed to give independent content creators a centralized, authenticated workspace to register accounts, publish and manage written posts with cover imagery, and receive real-time activity notifications.

### 2.2 Objectives

1. **Secure Creator Onboarding & Access Control:** Provide email-and-password registration and login backed by `bcrypt` password hashing and stateless JSON Web Token (JWT) authentication.
2. **Author-Scoped Content Management:** Enable authenticated creators to create, read, update, and delete their own posts (`draft` or `published`) with category tagging and cover images, while enforcing strict author ownership.
3. **Efficient Content Retrieval:** Support server-side paginated retrieval of a creator's posts so content lists remain responsive as post volume grows.
4. **Media-Rich Publishing:** Allow creators to upload cover images (JPEG, PNG, WEBP, GIF up to 5 MB) to cloud object storage (Cloudinary) and attach the resulting URLs to posts.
5. **Real-Time Activity Awareness:** Deliver live notifications via Socket.IO when new posts are created.

### 2.3 Target Users & User Problems

| Target User | Core Problem Addressed |
| :--- | :--- |
| **Independent Content Creators / Writers** | Need a straightforward, authenticated workspace to draft, categorize, illustrate, and manage posts without public exposure of unpublished drafts or unauthorized edits by other users. |
| **Platform / API Developers & QA** | Need a well-structured, containerized REST + WebSocket backend with clear authentication boundaries, health checks, and testability. |

---

## 3. User Personas & User Journeys

### 3.1 Personas

1. **Aarav — Independent Creator**
   * **Goal:** Register an account, sign in securely, upload a cover image, and publish a new post from the web interface.
   * **Pain Point:** Needs clear validation feedback on forms and file uploads, and wants assurance that only he can view, edit, or delete his drafts and posts.
2. **Maya — Returning Creator**
   * **Goal:** Log in to her dashboard, review her account details and content, and stay informed in real time when new posts are published.
   * **Pain Point:** Expects session persistence across page refreshes and automatic redirection to login if her session expires or is unauthorized.

### 3.2 Practical User Journeys

#### Journey 1: Creator Registration & Authentication
1. Creator navigates to `/register` (guarded by `PublicRoute`, redirecting authenticated users to `/dashboard`).
2. Creator enters `name`, `email`, `password`, and `confirmPassword`. Client-side validation verifies required fields, email format, minimum 6-character password, and password confirmation match.
3. Client sends `POST /api/auth/register`. On `201 Created`, the user is redirected to `/login` after 2 seconds.
4. Creator submits credentials on `/login` (`LoginForm`). Client sends `POST /api/auth/login`, receives `{ token, user }`, stores both in `localStorage` via `AuthContext.login()`, and navigates to `/dashboard` (or the originally requested protected route).

#### Journey 2: Cover Image Upload & Post Creation
1. Authenticated creator navigates to `/create-post` (guarded by `ProtectedRoute`).
2. Creator selects an image file in `ImageUpload`. Client validates MIME type (`image/jpeg`, `image/png`, `image/webp`, `image/gif`) and size (`<= 5 MB`), then renders a local preview.
3. Creator clicks **Upload Image**, sending `multipart/form-data` (`image` field) to `POST /api/upload` with `Authorization: Bearer <token>`. Server streams the buffer to Cloudinary (`creator-platform` folder) and returns `{ url, publicId }`.
4. Creator enters `title` and `content` and submits the form to `POST /api/posts` with `{ title, content, coverImage }`. Server creates the `Post` document with `author: req.user._id`, emits a `newPost` Socket.IO event (when `io` is active), and returns `201 Created`. Creator is redirected to `/dashboard`.

#### Journey 3: Post Management via API (Backend-Supported)
1. Authenticated client requests `GET /api/posts?page=1&limit=5`. Server returns only posts where `author` matches `req.user._id`, sorted by `createdAt` descending, along with pagination metadata.
2. Client retrieves (`GET /api/posts/:id`), updates (`PUT /api/posts/:id`), or deletes (`DELETE /api/posts/:id`) a specific post. Server verifies `post.author` matches `req.user._id`, returning `403` if another user attempts access.

---

## 4. Product Scope

### 4.1 Implemented Functionality
* **User Registration & Login:** `POST /api/auth/register` and `POST /api/auth/login` with `bcrypt` hashing (`User` model `pre("save")` hook) and 7-day JWT issuance; frontend `/register` and `/login` pages.
* **JWT Authentication & Route Protection:** Backend `protect` middleware (`server/middlewares/auth.js`) verifying Bearer tokens and loading `req.user`; frontend `AuthContext`, Axios request/response interceptors (`401` auto-logout), `ProtectedRoute`, and `PublicRoute`.
* **User Profile API Operations:** `GET /api/users`, `GET /api/users/:id`, `PUT /api/users/:id`, and `DELETE /api/users/:id` with self-only modification/deletion checks.
* **Post CRUD & Author Access Control (API):** `POST /api/posts`, `GET /api/posts`, `GET /api/posts/:id`, `PUT /api/posts/:id`, and `DELETE /api/posts/:id` enforcing `author === req.user._id`.
* **Server-Side Pagination (API):** `GET /api/posts` supporting `page` and `limit` query parameters and returning `total`, `totalPages`, `hasNextPage`, and `hasPrevPage`.
* **Image Upload Pipeline:** `POST /api/upload` using Multer (`memoryStorage`, 5 MB limit, image MIME filtering) and Cloudinary streaming upload; frontend `ImageUpload` component with preview and validation.
* **Containerized Deployment Definitions:** Dockerfiles for client (Vite build + Nginx) and server (Node 18 Alpine), plus `docker-compose.yml` orchestrating `mongo`, `server`, and `client`.

### 4.2 Partially Implemented Functionality
* **Post Creation & Real-Time Notifications:** Frontend `/create-post` page and `Dashboard` Socket.IO listener exist, and `server.js` configures Socket.IO JWT auth and `io` injection, but runtime wiring defects prevent end-to-end execution (see Section 8).
* **Dashboard:** Displays authenticated user's name and email, logout button, and Socket.IO connection lifecycle, but post listing, statistics, and edit/delete actions are currently static placeholder bullet points (`Dashboard.jsx`).
* **User Registration via `/api/users/register`:** Endpoint exists and returns a JWT + DTO, but double-hashes passwords due to manual `bcrypt.hash` combined with `User` `pre("save")` hook.
* **API Documentation (Postman):** `docs/POSTMAN_GUIDE.md` and environment/collection JSON files exist, but the collection contains empty `GET` request stubs without URLs, payloads, or test scripts.
* **Home & Footer UI:** `Home.jsx` (with `ConnectionTest.jsx`) and `Footer.jsx` exist in `client/src/`, but `App.jsx` renders an inline `<h1>Home</h1>` at `/` and does not mount `Footer`.

### 4.3 Planned Functionality
* **Full Dashboard Content Management UI:** Fetching and rendering paginated creator posts, displaying post statistics, and providing UI controls to edit and delete posts.
* **Complete Postman Collection:** Populating all endpoints, request bodies, and token-capture scripts documented in `docs/POSTMAN_GUIDE.md`.
* **Nginx API & WebSocket Reverse Proxy:** Routing `/api` and `/socket.io` traffic in containerized production deployments.

### 4.4 Out-of-Scope Functionality
* Public discovery feed / unauthenticated browsing of other creators' posts (all post endpoints require authentication and filter by `req.user._id`).
* Comments, likes, follower/following graphs, or direct messaging.
* Role-based access control (RBAC) beyond single-tier authenticated creator accounts and self/author ownership.
* OAuth / third-party SSO providers, password reset emails, or multi-factor authentication.
* Video/audio transcoding or non-image file uploads.

---

## 5. Functional Requirements

| ID | Category | Requirement Description | Current Layer Status |
| :--- | :--- | :--- | :--- |
| **FR-001** | User Registration | The system shall allow new users to register by providing `name`, `email`, and `password`, rejecting requests with missing required fields (`400`) or an already-registered email (`400`), and persisting the user with a `bcrypt`-hashed password (`201`). | Implemented (`/api/auth/register` + `/register` UI); `/api/users/register` has double-hash defect. |
| **FR-002** | User Login | The system shall authenticate users via `email` and `password` on `POST /api/auth/login`, returning `400` if fields are missing, `401` if credentials are invalid, and `200` with a signed JWT and user summary (`id`, `name`, `email`) on success. | Implemented (API + `/login` UI). |
| **FR-003** | JWT Authentication | The system shall sign JWTs containing `{ userId }` using `JWT_SECRET` with a 7-day expiration, store the token client-side in `localStorage`, and attach `Authorization: Bearer <token>` to outgoing API requests. | Implemented. |
| **FR-004** | Protected Routes | The system shall reject unauthenticated or invalid-token requests to protected API routes (`/api/users`, `/api/posts`, `/api/upload`) with `401`, redirect unauthenticated browser users from `/dashboard` and `/create-post` to `/login`, and redirect authenticated users away from `/login` and `/register` to `/dashboard`. | Implemented. |
| **FR-005** | User Profile Operations | The system shall provide authenticated API endpoints to list users (`GET /api/users`), retrieve a user by ID (`GET /api/users/:id`), update `name`/`email` (`PUT /api/users/:id`), and delete a user (`DELETE /api/users/:id`), restricting updates and deletions to the authenticated user's own ID (`403` otherwise). | Backend Implemented; no frontend UI. |
| **FR-006** | Post Creation | The system shall allow authenticated users to create a post (`POST /api/posts`) with required `title` and `content`, optional `category` (default `"General"`), `status` (`"draft"` or `"published"`, default `"draft"`), and `coverImage` (default `null`), associating `author` with `req.user._id`. | Backend + `/create-post` UI implemented (blocked at runtime by `app.js`/`server.js` `io` wiring). |
| **FR-007** | Post Retrieval | The system shall allow authenticated users to retrieve their own posts (`GET /api/posts`) sorted by `createdAt` descending, and retrieve a single post by ID (`GET /api/posts/:id`) returning `404` if not found. | Backend Implemented; no Dashboard list UI. |
| **FR-008** | Post Updating | The system shall allow the post author to update `title`, `content`, `category`, and `status` via `PUT /api/posts/:id`, returning `200` with the updated post. | Backend Implemented; no frontend UI. |
| **FR-009** | Post Deletion | The system shall allow the post author to delete their post via `DELETE /api/posts/:id`, returning `200` on success or `404` if the post does not exist. | Backend Implemented; no frontend UI. |
| **FR-010** | Author-Based Access Restrictions | The system shall enforce that `GET /api/posts` returns only posts authored by `req.user._id`, and `GET/PUT/DELETE /api/posts/:id` return `403 Forbidden` if `post.author` does not match `req.user._id`. | Backend Implemented. |
| **FR-011** | Paginated Content Retrieval | The system shall paginate `GET /api/posts` using `page` (default `1`) and `limit` (default `5`) query parameters and return `{ page, limit, total, totalPages, hasNextPage, hasPrevPage }` in the `pagination` response object. | Backend Implemented; no frontend UI. |
| **FR-012** | Image Upload | The system shall accept single-image uploads (`image` field, max `5 MB`, MIME types `image/jpeg`, `image/png`, `image/webp`, `image/gif`) on `POST /api/upload`, stream them to Cloudinary (`creator-platform` folder), and return `{ success: true, url, publicId }`. | Implemented. |
| **FR-013** | Real-Time Post Notifications | The system shall authenticate Socket.IO connections via `socket.handshake.auth.token` (JWT) and emit a `newPost` event containing `{ message, post: { _id, title } }` upon post creation, which connected clients display as a toast notification. | Partially Implemented (broken by `server.js` / `app.js` / `Dashboard.jsx` defects). |

---

## 6. Acceptance Criteria for Major Features

| Feature | Req ID | Acceptance Criteria |
| :--- | :--- | :--- |
| **User Registration** | FR-001 | 1. Submitting `name`, `email`, and `password` (`>= 6` chars, matching `confirmPassword` on UI) to `POST /api/auth/register` returns `201` with `{ success: true, message }`.<br>2. Submitting a duplicate email returns `400` (`"User already exists"`).<br>3. Submitting missing fields returns `400`.<br>4. Stored password in MongoDB is hashed and never returned in default queries (`select: false`). |
| **User Login & JWT** | FR-002, FR-003 | 1. Submitting valid credentials to `POST /api/auth/login` returns `200` with a JWT (7d expiry) and `{ id, name, email }`.<br>2. Submitting an unknown email or wrong password returns `401`.<br>3. Frontend stores `token` and `user` in `localStorage` and attaches `Authorization: Bearer <token>` on subsequent Axios requests.<br>4. Any `401` Axios response clears `localStorage` and redirects to `/login`. |
| **Route Protection** | FR-004 | 1. Requests to `/api/users`, `/api/posts`, or `/api/upload` without a valid Bearer token return `401`.<br>2. Unauthenticated navigation to `/dashboard` or `/create-post` redirects to `/login`.<br>3. Authenticated navigation to `/login` or `/register` redirects to `/dashboard`. |
| **Post CRUD & Ownership** | FR-006 – FR-010 | 1. `POST /api/posts` with `title` and `content` returns `201` with `author` set to `req.user._id`; missing `title` or `content` returns `400`.<br>2. `GET /api/posts/:id`, `PUT /api/posts/:id`, and `DELETE /api/posts/:id` return `403` when requested by a user other than `post.author`, and `404` when the ID does not exist. |
| **Pagination** | FR-011 | 1. `GET /api/posts?page=2&limit=5` skips 5 documents, returns up to 5 documents sorted newest-first, and accurately computes `total`, `totalPages`, `hasNextPage`, and `hasPrevPage`. |
| **Image Upload** | FR-012 | 1. Selecting a valid image (`<= 5 MB`, JPEG/PNG/WEBP/GIF) renders a local preview and enables **Upload Image**.<br>2. Files `> 5 MB` or unsupported MIME types are rejected on both client and server (`400`).<br>3. Valid authenticated upload to `POST /api/upload` returns `200` with Cloudinary `url` and `publicId`. |

---

## 7. Non-Functional Requirements

| ID | Category | Requirement |
| :--- | :--- | :--- |
| **NFR-001** | Security | Passwords shall be hashed using `bcrypt` (10 salt rounds) and excluded from default Mongoose projections (`select: false`). |
| **NFR-002** | Security | All non-public REST endpoints and Socket.IO connections shall require a valid JWT signed with `JWT_SECRET`. |
| **NFR-003** | Security | CORS shall restrict cross-origin requests with credentials to configured client origins (`CLIENT_URL`, defaulting to `http://localhost:5173`). |
| **NFR-004** | Security | File uploads shall be restricted to `5 MB` and whitelisted image MIME types (`jpeg`, `png`, `webp`, `gif`) to prevent oversized or arbitrary file ingestion. |
| **NFR-005** | Performance | Frontend Axios requests shall enforce a `10,000 ms` (`10s`) timeout. |
| **NFR-006** | Performance | Nginx production serving shall enable gzip compression and immutable 1-year caching for static assets while preventing caching of `index.html`. |
| **NFR-007** | Reliability | The backend shall expose `GET /api/health` returning server status and timestamp, and exit with status `1` if the initial MongoDB connection fails. |
| **NFR-008** | Usability | Forms (`LoginForm`, `Register`, `CreatePost`, `ImageUpload`) shall provide inline validation errors, loading/disabled button states during async operations, and toast feedback. |
| **NFR-009** | Maintainability | Backend code shall separate concerns into `config/`, `models/`, `middlewares/`, `controllers/`, and `routes/`, and frontend code into `pages/`, `components/`, `context/`, and `services/`. |
| **NFR-010** | Scalability | Uploaded images shall be streamed directly from memory (`multer.memoryStorage`) to Cloudinary rather than stored on ephemeral container local disks, and `GET /api/posts` shall enforce pagination. |

---

## 8. System Constraints, Assumptions & Dependencies

### 8.1 Constraints
* **MongoDB Requirement:** The backend cannot start without a reachable MongoDB instance (`MONGODB_URI` / `MONGODB_URI_TEST`).
* **Cloudinary Requirement:** Image upload (`POST /api/upload`) depends on valid `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, and `CLOUDINARY_API_SECRET` environment variables.
* **Single-Node Socket.IO:** Socket.IO runs in-memory on a single Node.js HTTP server without a Redis adapter.

### 8.2 Assumptions
* Clients support `localStorage` for persisting JWTs and serialized user objects.
* Production deployments supply environment variables prior to Node process startup (or fix ESM `dotenv.config()` ordering).

### 8.3 External & Runtime Dependencies
* **Database:** MongoDB (via `mongoose ^9.2.4`).
* **Media Storage:** Cloudinary (`cloudinary ^2.9.0`).
* **Real-Time Transport:** Socket.IO (`socket.io ^4.8.3` / `socket.io-client ^4.8.3`).
* **Runtime & Build:** Node.js (`node:18-alpine` server container, `node:20-alpine` client build container), Vite `^7.3.1`, Nginx (`nginx:alpine`).

---

## 9. Current Implementation Limitations

The following verified limitations and defects exist in the current codebase and must be accounted for in technical planning:

1. **Server Startup Failure (`server/server.js`):** Calls `app.use(cors(...))` without importing `cors`, causing a `ReferenceError` on startup.
2. **Socket.IO Shadowing & Null Dereference (`app.js`, `server.js`, `postController.js`):** `app.js` mounts `postRoutes(null)` before `errorHandler`, shadowing `postRoutes(io)` in `server.js`. Furthermore, `createPost` calls `io.emit(...)` without checking `if (io)`, and its `catch (error)` block references an undeclared `err` variable.
3. **Dashboard Placeholder & Missing Post UI (`Dashboard.jsx`):** The dashboard displays static placeholder text instead of fetching posts, pagination controls, statistics, or edit/delete actions. Additionally, `user.createdAt` is missing from `/api/auth/login` responses, rendering `Invalid Date`.
4. **Mismatched Toast Providers (`App.jsx`, `Dashboard.jsx`):** `App.jsx` mounts `react-toastify`'s `<ToastContainer />`, while `Dashboard.jsx` calls `react-hot-toast` without a mounted `<Toaster />`.
5. **Stale Socket Token (`socket.js`):** Reads `localStorage.getItem("token")` once at module evaluation rather than dynamically on `socket.connect()`.
6. **Nested `<form>` Elements (`pages/CreatePost.jsx`):** Embeds `ImageUpload`'s `<form>` inside the outer `CreatePost` `<form>`.
7. **Double Password Hashing (`userController.js`):** `POST /api/users/register` hashes the password before `User.create()`, which triggers `User.js`'s `pre("save")` hook a second time.
8. **Environment Variable & Proxy Inconsistencies:**
   * `README.md` documents `MONGO_URI` instead of `MONGODB_URI`.
   * `server.js` references `FRONTEND_URL` in one `cors()` call while `app.js`, Socket.IO, and `.env.example` use `CLIENT_URL`.
   * `Register.jsx` uses relative `fetch("/api/auth/register")`, which relies on Vite's dev proxy and is not proxied by `client/nginx.conf`.
   * `cloudinary.js` evaluates `process.env.CLOUDINARY_*` at ES module import time before `dotenv.config()` runs in `server.js`.
9. **Incomplete Test & Postman Coverage:** Backend tests cover only `/api/auth` (5 cases); frontend tests cover only `App` smoke render and `LoginForm` (4 cases); Postman collection requests are unconfigured stubs.

---

## 10. Possible Future Improvements

*(Note: None of the following items are currently implemented.)*

1. **Creator Content Dashboard:** Implement paginated post cards, status filtering (`draft` / `published`), inline post editing (including `coverImage` updates), and post deletion on `Dashboard.jsx`.
2. **Real-Time Multi-Event Sync:** Emit Socket.IO events for `postUpdated` and `postDeleted` in addition to `newPost`, and refresh `socket.auth.token` on login/connect.
3. **Asset Lifecycle Management:** Delete orphaned Cloudinary images via `cloudinary.uploader.destroy(publicId)` when a post is deleted or its cover image is replaced.
4. **Input Validation & Security Hardening:** Adopt the stricter validation rules from the unused `userSchema.js` (email regex, length limits), clamp `page`/`limit` bounds in `getPosts`, and add rate limiting and HTTP security headers (`helmet`).
5. **Test & CI Expansion:** Add Supertest integration tests for `/api/posts`, `/api/users`, `/api/upload`, and ownership checks, plus React Testing Library tests for `Dashboard`, `CreatePost`, `Register`, and `AuthContext`.
6. **Deployment Hardening:** Add `/api` and `/socket.io` reverse-proxy blocks to `client/nginx.conf` for unified Docker Compose routing.
