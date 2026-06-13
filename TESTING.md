# Testing Guidelines — ScribeTalk SaaS

This guide explains how to audit and test the full-stack **ScribeTalk Consultation Recording Manager** application locally.

---

## 📋 Prerequisites
* **Node.js** (v18.0.0 or higher)
* **npm** (v9.0.0 or higher)
* **MongoDB** (optional; the application falls back to a JSON-based database in `backend/data/` if MongoDB is offline or disconnected)

---

## 🛠️ Step-by-Step Testing Flow

### 1. Database Initialization
Before running the tests, populate the database with mock records and seed a user:
```bash
npm run seed
```
Verify the output log:
* If MongoDB is online: `✅ MongoDB Connected`
* If MongoDB is offline: `⚠️ MongoDB connection failed. Falling back to local persistent JSON files database.` followed by `✅ Seeding completed successfully!`

### 2. Startup Server
Run the concurrently script from the root workspace directory to spin up both servers:
```bash
npm run dev
```
Open your terminal logs. The output must report:
* Frontend ready at: `http://localhost:5173/`
* Backend active at: `http://localhost:5000`

---

## 🔍 Verification Checklist

### Phase 1: Authentication & Sessions
1. Navigate to `http://localhost:5173/login`.
2. Verify the **"Autofill Seed Credentials"** button fills `demo@example.com` and `password123`.
3. Click **Sign In** and verify that you are redirected to the Dashboard.
4. Try accessing `http://localhost:5173/recordings` directly in a private/incognito window. It should redirect you back to `/login` (Protected Route verification).
5. Click **Sign Out** in the bottom-left sidebar. Verify the localStorage token is cleared and you return to `/login`.

### Phase 2: Dashboard Analytics & Activity
1. Sign in using the seed user.
2. Verify the **4 KPI Widgets**:
   * *Total Recordings* (5)
   * *Uploads This Month* (5)
   * *Unique Tags* (12)
   * *Storage Used* (~195 KB)
3. Check the custom **Monthly Activity Bar Chart** (built with pure CSS and HSL variables). Hover over the bars to trigger micro-animations.
4. Verify that the **Recent Activity Timeline** (showing details like `"Uploaded recording" for client Emily Watson`) lists the seeded items.

### Phase 3: Library & Advanced Search/Filters
1. Click **Recordings** in the sidebar.
2. Toggle between **Grid view** and **List view** using the layout buttons at the top-right.
3. Test the **Search Bar**:
   * Type `Watson` and verify only the "Initial Therapy Intake Session" remains.
   * Clear the search bar.
4. Test the **Filters Drawer**:
   * Click the **Filters** button.
   * Type `legal` in the Tag filter field and check that only the legal consultation is listed.
   * Click **Clear** to reset the library filter.
5. Test the **Sort Dropdown** (Newest Upload, Oldest Upload, Newest Consultation, Oldest Consultation).

### Phase 4: Recording Upload & Metadata Modifications
1. Click the **Upload Recording** button at the top-right of the library page.
2. Fill in the fields:
   * **Title**: `Weekly Sync Q2`
   * **Client Full Name**: `Jane Doe`
   * **Consultation Date**: Choose any date.
   * **Tags**: `sync, q2, weekly`
3. Drag & drop or select an audio file (under 50MB, `.mp3`, `.wav`, or `.m4a`).
4. Click **Save Recording**. Verify that a green checkmark appears and the modal closes, adding your card to the library grid.
5. Click the small **Edit icon** on any grid card. Modify its description and tags, then click **Update Details**. Verify that the card displays the updated tags immediately.
6. Click the small **Trash icon** on a card:
   * Select **Soft Delete (Move to Bin)**. Verify that the card is hidden from the library.
   * Select **Permanent Delete**. Verify that both the database record and the audio file in `backend/uploads/` are completely removed.

### Phase 5: Custom Audio Player & Detailed Notes
1. Click the **Listen** button on any recording card.
2. Verify that:
   * The reactive **25-bar Waveform Visualizer** is rendered.
   * The **Play/Pause** button controls playback (and the timeline timer increments).
   * The **Scrub bar** allows dragging to change playback position.
   * The **Speed modifier button** (`1x`) cycles playback speeds (`0.5x`, `1x`, `1.5x`, `2x`).
   * The **Volume slider** adjusts volume.
   * The **Download** button works and serves the static file.
3. Verify the **Session Audit Details** card displays exact dates, uploaded time, size, and tags.
4. Check the **Consultation Summary Notes** panel at the bottom.

### Phase 6: Profile Settings & Diagnostics
1. Click **Profile** in the sidebar. Edit the user name and verify that the sidebar user card updates immediately upon saving.
2. Test the password change function (entering `password123` as current, and a new password).
3. Click **Settings** in the sidebar.
4. Verify the **Theme Toggle** changes the app theme between Light Mode and Dark Mode.
5. Check the **Database Diagnostics** widget:
   * Verify it displays:
     * **Engine**: `JSON File System (Active Fallback)` (if MongoDB is offline) or `MongoDB Server (Connection Active)` (if MongoDB is online).
     * **Uploads Directory**: `backend/uploads/`
     * **Status**: `Active & Healthy`

---

## ⌨️ Command cheatsheet

| Action | Command | Working Directory |
| :--- | :--- | :--- |
| Install All Dependencies | `npm run install:all` | Root Directory |
| Seed Database | `npm run seed` | Root Directory |
| Start Dev Servers | `npm run dev` | Root Directory |
| Build Frontend Bundle | `npm run build` | `frontend/` |
| Start Backend Standalone | `npm run backend` | Root Directory |
| Start Frontend Standalone | `npm run frontend` | Root Directory |
