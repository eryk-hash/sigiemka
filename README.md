# HustleOS

HustleOS is a production-ready full-stack SaaS starter for students and young operators who want to build discipline, track income, and improve behavior daily. It is not a passive tracker. The product pushes users to set a goal, commit to daily action, log real work, and respond to blunt performance feedback.

## Stack

- Next.js App Router + React
- Next.js API routes
- MongoDB + Mongoose
- JWT auth with HTTP-only cookies
- bcrypt password hashing
- Tailwind CSS v4
- Recharts

## Production Features

- JWT register/login/logout
- Mandatory onboarding before dashboard access
- Monthly income goal
- Primary income stream
- Three default daily actions
- Persistent income logs
- Persistent time logs
- Customizable daily checklist with emoji, add, complete, delete
- XP and level system where `level = floor(xp / 1000)`
- Weekly challenges with claimable XP
- Rule-based AI performance feedback via `/insights`
- Daily caption via `/daily-caption`
- In-app notification bell with read state
- Leaderboard ranked by XP, income, and streak
- Custom dashboard widget order saved to MongoDB
- Profile editor for username, income goal, streams, and social links
- Content tracking with platform, views, leads, and income
- Money-flow visualization by income stream
- Loading, success, and error states

## Key API Routes

- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/logout`
- `GET /me`
- `POST /onboarding`
- `GET /profile`
- `PATCH /profile`
- `GET /dashboard`
- `GET /daily-caption`
- `GET /insights`
- `GET /leaderboard`
- `GET /notifications`
- `POST /notifications`
- `PATCH /notifications/:id`
- `GET /income`
- `POST /income`
- `GET /tasks`
- `POST /tasks`
- `PATCH /tasks/:id`
- `DELETE /tasks/:id`
- `GET /time`
- `POST /time`
- `GET /content`
- `POST /content`
- `GET /challenges`
- `POST /challenges/:id/claim`

## Data Models

### User

- `email`
- `password`
- `username`
- `monthly_goal`
- `primary_income_stream`
- `custom_income_streams`
- `default_daily_tasks`
- `xp`
- `level`
- `widget_order`
- `social_links`
- `total_income`
- `onboarded`
- `createdAt`

### Income

- `user_id`
- `source_name`
- `amount`
- `date`

### Task

- `user_id`
- `title`
- `emoji`
- `completed`
- `date`

### TimeLog

- `user_id`
- `hours`
- `date`

### Challenge

- `user_id`
- `type`
- `target`
- `progress`
- `completed`
- `week_start`

### Content

- `user_id`
- `platform`
- `posts`
- `views`
- `leads_generated`
- `income_generated`
- `date`

### Notification

- `user_id`
- `message`
- `type`
- `read`
- `createdAt`

## Run Locally

1. Install dependencies:

```bash
npm install
```

2. Create `.env.local`:

```bash
cp .env.example .env.local
```

3. Add environment variables:

```bash
MONGODB_URI=mongodb://127.0.0.1:27017/hustleos
JWT_SECRET=replace-with-a-long-random-secret
```

4. Start MongoDB locally or use MongoDB Atlas.

5. Optional: seed a demo account:

```bash
MONGODB_URI=mongodb://127.0.0.1:27017/hustleos npm run seed
```

Demo credentials:

```txt
email: demo@hustleos.app
password: hustleos123
```

6. Start the app:

```bash
npm run dev
```

7. Open:

```txt
http://localhost:3000
```

## Deploy To Vercel

1. Push the project to GitHub.
2. Create a MongoDB Atlas cluster.
3. In Vercel, import the repo.
4. Add environment variables:

```txt
MONGODB_URI=<your MongoDB Atlas connection string>
JWT_SECRET=<long random secret>
```

5. Deploy.

The app uses Next.js API routes and is compatible with Vercel serverless functions.

## Notes

- The notification system is MVP in-app notifications. Browser push notifications can be added later with service workers.
- Rate limiting is basic in-memory protection for API abuse. For multi-instance production, use Redis or a hosted rate limiter.
- The AI coach is rule-based by design. It can later be replaced or augmented with an LLM.

# sigiemka
