# 📋 Paste Bin App

A simple Pastebin-like web application where users can create text pastes and share them using a short link.  
Pastes can optionally **expire after a given time** or **after a maximum number of views**.

Built with **Next.js (App Router)** on the frontend and **Node.js + Express + Sequelize + PostgreSQL** on the backend.

---

## ✨ Features

- 📝 Create text pastes instantly
- 🔗 Generate short, shareable links
- ⏳ Auto-expire pastes by time (minutes)
- 👁 Auto-expire pastes by number of views
- 🗑 Automatically deletes expired pastes
- ⚡ Fast and minimal UI
- 🌙 Dark-mode styled interface

---

## 🛠 Tech Stack

### Frontend

- **Next.js 14 (App Router)**
- **TypeScript**
- **Tailwind CSS**
- Fetch API

### Backend

- **Node.js**
- **Express.js**
- **Sequelize ORM**
- **PostgreSQL**
- **NanoID** (for short links)

---

## ⚙️ Environment Variables

### Backend (`backend/.env`)

PORT=5000
DATABASE_URL=postgresql://username:password@host:5432/dbname

NEXT_PUBLIC_API_URL=http://localhost:5000


## Getting Started

## 1.Clone the repository

git clone https://github.com/your-username/mini-pastebin.git
cd mini-pastebin

## 2.Backend Setup

cd backend
npm install
npm run dev


## Server will start at:

http://localhost:5000


Database tables are auto-created using Sequelize.

## 3.Frontend Setup

cd frontend
npm install
npm run dev


## App will be available at:

http://localhost:3000

## API Endpoints

# 1.Create Paste

POST /api/pastes

{
  "content": "Hello World!",
  "expireMinutes": 60,
  "maxViews": 5
}


Response

{
  "shortId": "a1B2c3D4"
}

# 2.Get Paste

GET /api/pastes/:id

Responses

200 → Paste content

404 → Paste not found

410 → Paste expired


## Expiry Logic

A paste is considered expired if:

# Current time > expiresAt

# OR views >= maxViews

Expired pastes are automatically deleted on access.