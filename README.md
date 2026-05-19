# GoalSync - Enterprise Goal Setting & Tracking Portal

GoalSync is a modern, responsive, and production-ready enterprise goal management platform built with Next.js 15, Tailwind CSS, shadcn/ui, and MongoDB.

## Features

- **Role-based Dashboards:** Custom views for Employees, Managers, and Admins.
- **Goal Management:** Create, track, and measure OKRs and KPIs.
- **Approval Workflow:** Managers can review, approve, or return goals.
- **Progress Tracking:** Automated calculation engines for different unit types (Numeric, Percentage, Timeline).
- **Analytics:** Visual insights into team and company performance using Recharts.
- **Premium UX:** Smooth animations with Framer Motion, sleek dark mode UI, and responsive design.

## Tech Stack

- **Frontend:** Next.js 15 (App Router), React, TypeScript, Tailwind CSS, shadcn/ui, Recharts, Framer Motion
- **Backend:** Next.js API Routes
- **Database:** MongoDB Atlas with Mongoose
- **Authentication:** Custom JWT-based Role-Based Access Control
- **Styling:** Tailwind CSS v4

## Quick Setup Guide

### 1. Environment Variables

Create a `.env.local` file in the root directory:

```env
MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/goalsync?retryWrites=true&w=majority
JWT_SECRET=your_super_secret_jwt_key_here
```

*(Note: For local demo purposes without MongoDB Atlas, you can use a local MongoDB connection: `mongodb://127.0.0.1:27017/goalsync`)*

### 2. Install Dependencies

```bash
npm install
```

### 3. Seed Database (Demo Users)

Run the development server first:

```bash
npm run dev
```

Then visit `http://localhost:3000/api/seed` or click the "Seed DB" button on the login page to generate the default demo users:

- **Admin:** admin@goalsync.com
- **Manager:** manager@goalsync.com
- **Employee:** employee@goalsync.com
*(Password for all: password123)*

### 4. Start Development Server

```bash
npm run dev
```
Navigate to `http://localhost:3000` to view the application.

## Deployment to Vercel

1. Push this code to a GitHub repository.
2. Go to [Vercel](https://vercel.com/) and import the repository.
3. Add the `MONGODB_URI` and `JWT_SECRET` environment variables in the Vercel dashboard.
4. Click "Deploy".
