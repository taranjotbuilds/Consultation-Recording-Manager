# Quick Startup Guide — ScribeTalk

This guide helps you start the **ScribeTalk** full-stack application on your local machine.

---

## 🚀 Recommended: Launch Full-Stack in One Command

Run the following command in the **root workspace directory** to start both the frontend and backend servers concurrently:
```bash
npm run dev
```

---

## ⚙️ Alternate: Launch Services Independently

If you prefer to run the backend and frontend in separate terminals:

### 1. Start Express Backend
```bash
npm run backend
```
* **Directory**: Root Workspace
* **Listening Port**: `5000`
* **Direct Script Command**: `npm run dev --prefix backend`

### 2. Start Vite Frontend
```bash
npm run frontend
```
* **Directory**: Root Workspace
* **Listening Port**: `5173`
* **Direct Script Command**: `npm run dev --prefix frontend`

---

## 💾 Database Setup

No configuration is required to test the application! The backend includes a smart failover router:
1. **Fallback (Zero-Config)**: If MongoDB is not running, the server automatically defaults to local JSON databases in `backend/data/`.
2. **MongoDB (Production)**: To use MongoDB, ensure a MongoDB server is running locally on port `27017` (or modify `backend/.env` to point to a MongoDB Atlas URI). The application will automatically detect it and connect.

To populate your database (either MongoDB or JSON Fallback) with initial demo records, run:
```bash
npm run seed
```

---

## 🔑 Environment Variables

The configuration variables are pre-configured in `.env` files. If you need to make changes, inspect:

### Backend Configuration (`backend/.env`)
```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/consultation-manager
JWT_SECRET=supersecretjwttokenkey987654321
NODE_ENV=development
```

### Frontend Configuration (`frontend/.env`)
```env
VITE_API_URL=http://localhost:5000/api
```

---

## 🌐 URLs to Open in Browser

* **Application UI**: [http://localhost:5173](http://localhost:5173) (Sign in using `demo@example.com` / `password123` or click Autofill).
* **API Server Health Check**: [http://localhost:5000/api/health](http://localhost:5000/api/health) (Reports server status and the active database engine).
