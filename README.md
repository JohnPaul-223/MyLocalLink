# LocaLink - Real-time Secure Tracking App

LocaLink is a premium, secure, real-time web application designed for tracking trusted individuals, communication, and geofence notifications.

## 🚀 Features

- **Real-time Tracking**: Background GPS updates using Supabase Realtime.
- **Premium Map UI**: Dark-themed interactive map with Leaflet.
- **Secure Communication**: Real-time chat (Supabase) and WebRTC call foundations.
- **Admin Dashboard**: Manage users, groups, and geofences.
- **Geofencing**: Automatic entry/exit detection and logging.
- **Privacy First**: Row-Level Security (RLS) ensures only authorized users see locations.

## 🛠️ Tech Stack

- **React + Vite**
- **Supabase** (Auth, DB, Realtime)
- **Leaflet** (Maps)
- **Framer Motion** (Animations)
- **Lucide React** (Icons)

## 📦 Setup & Installation

1. **Clone the repository**
2. **Install dependencies**:
   ```bash
   npm install
   ```
3. **Configure Supabase**:
   - Done! Your credentials for `ugspkzccuifbqktdkxhb.supabase.co` have been added to the `.env` file.
   - **Action Required**: You still need to run the SQL schema in your Supabase SQL Editor.
4. **Environment Variables**:
   - The `.env` file has been created for you.
5. **Run Locally**:
   ```bash
   npm run dev
   ```

## 🏗️ Deployment (Vercel)

1. **Push your code to GitHub**.
2. **Connect to Vercel**:
   - Go to [vercel.com](https://vercel.com).
   - Import your GitHub repository.
   - In the "Environment Variables" section, add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.
3. **Deploy**!

## 🛡️ Security

- **RLS**: Row-Level Security is enabled on all tables.
- **Auth**: Secured via Supabase JWT.
- **Visibility**: Users only see locations of people in their shared "Groups".

---
Developed with ❤️ by Antigravity
