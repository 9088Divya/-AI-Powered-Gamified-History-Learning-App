# ⏳ ChronoQuest — AI-Powered Gamified History Learning App

> **Duolingo × RPG Story Game × Interactive History Documentary**
> Built with Flutter · Node.js · MongoDB Atlas · OpenAI · Firebase

---

## 📐 Architecture Overview

```
chronoquest/
├── backend/                    # Node.js / Express REST API
│   ├── src/
│   │   ├── app.js              # Express app (middleware, routes)
│   │   ├── server.js           # Entry point
│   │   ├── config/             # Firebase, constants
│   │   ├── db/
│   │   │   ├── connection.js   # MongoDB Atlas connection
│   │   │   ├── schemas.js      # XP, Achievements, Leaderboard, Challenge, Notification, DailyReward models
│   │   │   └── seed.js         # Database seeder
│   │   ├── middleware/
│   │   │   ├── auth.middleware.js      # JWT protect + authorize RBAC
│   │   │   ├── error.middleware.js     # Global error handler + AppError
│   │   │   └── validate.middleware.js  # Joi request validation
│   │   ├── modules/
│   │   │   ├── auth/           # register, login, Google OAuth, refresh, logout
│   │   │   ├── users/          # profile, achievements, daily reward, FCM token
│   │   │   ├── lessons/        # CRUD, completion, AI generation
│   │   │   ├── quiz/           # quiz fetch, submission grading, AI generation
│   │   │   ├── xp/             # XP engine, leaderboard
│   │   │   ├── challenges/     # daily challenge, submission
│   │   │   ├── leaderboard/    # global, weekly, country rankings
│   │   │   ├── notifications/  # FCM push notifications
│   │   │   └── admin/          # dashboard, user management, analytics
│   │   ├── services/
│   │   │   └── ai.service.js   # OpenAI lesson + quiz generation
│   │   └── utils/
│   │       ├── jwt.utils.js    # Token generation/verification
│   │       ├── logger.js       # Winston logger
│   │       └── response.utils.js # Standardized API responses
│   ├── .env.example
│   ├── Dockerfile
│   ├── railway.toml
│   ├── render.yaml
│   └── package.json
│
├── frontend/                   # Flutter cross-platform app
│   ├── lib/
│   │   ├── main.dart           # App entry + Firebase init
│   │   ├── core/
│   │   │   ├── constants/      # Routes, API endpoints
│   │   │   ├── network/        # Dio client + JWT interceptor
│   │   │   ├── router/         # GoRouter + auth guards + shell
│   │   │   └── theme/          # Material 3 dark cinematic theme
│   │   ├── features/
│   │   │   ├── auth/           # Splash, Onboarding, Login, Register + providers
│   │   │   ├── home/           # Dashboard, hero banner, XP card, lesson cards
│   │   │   ├── lesson/         # Narrative engine, dialogue, choices, fact cards
│   │   │   ├── quiz/           # Quiz UI, answer grading, results screen
│   │   │   ├── skill_tree/     # Era node tree with lock/unlock states
│   │   │   ├── leaderboard/    # Podium, global/weekly/country tabs
│   │   │   ├── profile/        # Stats, achievements, settings
│   │   │   └── daily_challenge/# Daily quiz with timer
│   │   └── shared/             # Reusable widgets and models
│   └── pubspec.yaml
│
└── docker-compose.yml          # Local development environment
```

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- Flutter 3.16+
- MongoDB Atlas account (free tier works)
- Firebase project
- OpenAI API key

---

## ⚙️ Backend Setup

### 1. Install dependencies
```bash
cd chronoquest/backend
npm install
```

### 2. Configure environment
```bash
cp .env.example .env
# Edit .env with your credentials
```

Required `.env` values:
```env
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/chronoquest
JWT_ACCESS_SECRET=your_64_char_random_secret
JWT_REFRESH_SECRET=your_64_char_random_secret
OPENAI_API_KEY=sk-your_key_here
FIREBASE_PROJECT_ID=your-project-id
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
FIREBASE_CLIENT_EMAIL=firebase-adminsdk@your-project.iam.gserviceaccount.com
```

### 3. Seed the database
```bash
npm run seed
```
This creates:
- 15 achievement definitions
- Sample "Rubicon Crisis" lesson (Ancient Rome, Chapter 1)
- 5-question quiz with MCQ, True/False, and Timeline
- Today's daily challenge
- Admin user: `admin@chronoquest.io`

### 4. Start development server
```bash
npm run dev
# API available at http://localhost:5000
# Health check: http://localhost:5000/health
```

---

## 📱 Flutter Frontend Setup

### 1. Install Flutter dependencies
```bash
cd chronoquest/frontend
flutter pub get
```

### 2. Configure Firebase
```bash
# Install FlutterFire CLI
dart pub global activate flutterfire_cli

# Configure for your Firebase project
flutterfire configure --project=your-firebase-project-id
# This generates: lib/firebase_options.dart
```

### 3. Add font assets
Download and place in `assets/fonts/`:
- `Cinzel-Regular.ttf` — [Google Fonts](https://fonts.google.com/specimen/Cinzel)
- `Cinzel-Bold.ttf`
- `CrimsonPro-Regular.ttf` — [Google Fonts](https://fonts.google.com/specimen/Crimson+Pro)
- `CrimsonPro-Italic.ttf`

### 4. Set API URL
```bash
# Run with custom API URL (development)
flutter run --dart-define=API_URL=http://localhost:5000/api

# Production
flutter run --dart-define=API_URL=https://your-api.railway.app/api
```

### 5. Run the app
```bash
flutter run
```

---

## 🐳 Local Development with Docker

```bash
# Start MongoDB + API + Mongo Express
docker-compose up -d

# View logs
docker-compose logs -f api

# Run seeder inside container
docker-compose exec api npm run seed

# Stop everything
docker-compose down
```

MongoDB admin UI available at: http://localhost:8081

---

## 🔌 Complete API Reference

### Authentication
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/register` | ❌ | Register new user |
| POST | `/api/auth/login` | ❌ | Email/password login |
| POST | `/api/auth/google` | ❌ | Firebase Google auth |
| POST | `/api/auth/refresh` | ❌ | Refresh access token |
| POST | `/api/auth/logout` | ✅ | Logout + invalidate token |
| GET | `/api/auth/me` | ✅ | Get current user |

### Users
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/users/profile` | ✅ | Full profile with rank |
| PUT | `/api/users/profile` | ✅ | Update username, avatar, bio |
| GET | `/api/users/achievements` | ✅ | All achievements + progress |
| POST | `/api/users/fcm-token` | ✅ | Update FCM push token |
| GET | `/api/users/daily-reward` | ✅ | Claim daily login reward |
| GET | `/api/users/:id/public` | ❌ | Public profile by user ID |

### Lessons
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/lessons` | Optional | All published lessons (paginated) |
| GET | `/api/lessons/era/:era` | Optional | Lessons by era |
| GET | `/api/lessons/:id` | Optional | Single lesson with steps |
| POST | `/api/lessons/:id/complete` | ✅ | Mark lesson complete, award XP |
| POST | `/api/lessons/:id/rate` | ✅ | Rate lesson 1-5 |
| POST | `/api/lessons` | 🔐 Admin | Create lesson |
| PUT | `/api/lessons/:id` | 🔐 Admin | Update lesson |
| POST | `/api/lessons/generate/ai` | 🔐 Admin | AI-generate lesson |

### Quiz
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/quiz/:lessonId` | ✅ | Get quiz (answers hidden) |
| POST | `/api/quiz/submit` | ✅ | Submit answers, get grade + XP |
| GET | `/api/quiz/history/me` | ✅ | My quiz submission history |
| POST | `/api/quiz/generate/ai` | 🔐 Admin | AI-generate quiz |

### XP & Leaderboard
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/xp/me` | ✅ | XP summary + level progress |
| GET | `/api/xp/history` | ✅ | XP transaction log |
| GET | `/api/leaderboard` | ❌ | Global/weekly/country rankings |
| GET | `/api/leaderboard/me` | ✅ | My current rank |

### Daily Challenge
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/challenges/daily` | ✅ | Today's challenge |
| POST | `/api/challenges/submit` | ✅ | Submit challenge answers |
| GET | `/api/challenges/history` | ✅ | My challenge history |

### Notifications
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/notifications` | ✅ | My notifications |
| PUT | `/api/notifications/:id/read` | ✅ | Mark read |
| PUT | `/api/notifications/read-all` | ✅ | Mark all read |
| POST | `/api/notifications/send` | 🔐 Admin | Send FCM notification |
| POST | `/api/notifications/send-reminders` | 🔐 Admin | Send daily reminders |

### Admin
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/admin/stats` | 🔐 Admin | Dashboard analytics |
| GET | `/api/admin/users` | 🔐 Admin | User management |
| PUT | `/api/admin/users/:id/ban` | 🔐 Admin | Ban/unban user |
| PUT | `/api/admin/users/:id/role` | 🔐 Admin | Change user role |
| PUT | `/api/admin/lessons/:id/publish` | 🔐 Admin | Publish/unpublish lesson |

---

## 🗄️ MongoDB Schema Summary

| Collection | Key Fields |
|-----------|-----------|
| **users** | username, email, password(hashed), xp, level, title, streak, progress, achievements, refreshTokens |
| **lessons** | title, era, civilization, steps[], choices[], difficulty, isPublished, completionCount |
| **quizzes** | lessonId, questions[{type, options, baseXp}], passingScore, difficultyLevel |
| **quizsubmissions** | userId, lessonId, answers[], score, xpEarned, streakMultiplier |
| **xptransactions** | userId, amount, reason, balanceBefore, balanceAfter, metadata |
| **achievementdefinitions** | achievementId, condition{type,threshold}, xpReward, rarity |
| **challenges** | date(unique), era, questions[], bonusXp, timeLimitSeconds |
| **challengecompletions** | userId+date(unique), score, xpEarned, isPerfect |
| **notifications** | userId, type, title, body, fcmMessageId, isRead |
| **dailyrewards** | userId, day(1-7), xpReward, claimedAt |

---

## 🤖 AI Integration

### Lesson Generation
```bash
POST /api/lessons/generate/ai
Authorization: Bearer <admin_token>

{
  "era": "ancient_egypt",
  "civilization": "New Kingdom Egypt",
  "chapter": 1,
  "topic": "The Mystery of Tutankhamun's Tomb",
  "difficulty": "intermediate"
}
```
Returns: Complete lesson with 5-6 narrative steps, dialogue, fact cards, and 3-choice story decision.

### Quiz Generation
```bash
POST /api/quiz/generate/ai
Authorization: Bearer <admin_token>

{
  "lessonId": "...",
  "era": "ancient_egypt",
  "topic": "Tutankhamun and the New Kingdom",
  "difficulty": "medium",
  "questionCount": 5
}
```
Returns: Mixed MCQ, True/False, Timeline questions with explanations.

---

## 🔐 Security Features

- **JWT** access tokens (15min) + refresh tokens (7 days) with rotation
- **Refresh token reuse detection** — invalidates all sessions on suspicious activity
- **bcryptjs** password hashing (salt rounds: 12)
- **Helmet.js** HTTP security headers
- **express-mongo-sanitize** — MongoDB injection prevention
- **express-rate-limit** — 100 req/15min global, 20/15min auth routes
- **Joi** input validation on all endpoints
- **CORS** whitelist configuration
- **Role-based access control** — user / moderator / admin

---

## 🚢 Deployment

### Railway (Recommended — Free tier)

```bash
# Install Railway CLI
npm install -g @railway/cli

# Login and deploy
railway login
cd chronoquest/backend
railway init
railway up

# Set environment variables
railway variables set MONGODB_URI="..." JWT_ACCESS_SECRET="..." ...
```

### Render

1. Connect GitHub repo to Render
2. Create new **Web Service** → point to `/backend`
3. Build command: `npm ci --production`
4. Start command: `npm start`
5. Add environment variables in Render dashboard
6. `render.yaml` in `/backend` handles the rest

### Flutter — Play Store / App Store

```bash
# Android release
flutter build appbundle --dart-define=API_URL=https://your-api.railway.app/api

# iOS release
flutter build ipa --dart-define=API_URL=https://your-api.railway.app/api
```

---

## 🔥 Firebase Setup

1. Create project at [console.firebase.google.com](https://console.firebase.google.com)
2. Enable **Authentication** → Google Sign-In provider
3. Enable **Cloud Messaging** (FCM)
4. Go to **Project Settings → Service Accounts → Generate New Private Key**
5. Copy values to backend `.env`:
   - `FIREBASE_PROJECT_ID`
   - `FIREBASE_CLIENT_EMAIL`
   - `FIREBASE_PRIVATE_KEY`
6. Run `flutterfire configure` in Flutter project

---

## 🌟 XP & Level System

| Level | Title | Min XP |
|-------|-------|--------|
| 1 | Novice Scholar | 0 |
| 2 | Apprentice Scribe | 500 |
| 3 | Junior Historian | 1,200 |
| 4 | History Seeker | 2,200 |
| 5 | Chronicle Adept | 3,500 |
| 6 | Era Explorer | 5,000 |
| 7 | Civilization Scholar | 7,000 |
| 8 | Chronicle Knight | 9,500 |
| 9 | Epoch Master | 12,500 |
| 10 | Grand Historian | 16,000 |
| 11 | Time Sage | 20,000 |
| 12 | Ancient Archivist | 25,000 |
| 13 | Chronicle Warlord | 31,000 |
| 14 | Eternal Chronicler | 38,000 |
| 15 | Legend of Ages | 46,000 |

### XP Sources
| Action | XP |
|--------|-----|
| Complete lesson | 200–500 |
| Quiz correct answer | 50 base + speed bonus |
| Perfect quiz score | +50% bonus |
| Daily challenge | Up to 250 |
| Daily login | 100–500 (7-day cycle) |
| Achievement unlock | 100–2,000 |
| Streak multiplier | ×1.0 to ×1.5 |
| Combo multiplier | ×1.0 to ×2.0 |

---

## 🧪 Testing

```bash
# Backend unit tests
cd backend && npm test

# Flutter widget tests
cd frontend && flutter test

# API integration test (manual)
curl http://localhost:5000/health
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@chronoquest.io","password":"AdminPass123!"}'
```

---

## 📦 Tech Stack Summary

| Layer | Technology |
|-------|-----------|
| Mobile App | Flutter 3.16+, Dart |
| State Management | Riverpod 2.4 |
| Navigation | GoRouter 13 |
| HTTP Client | Dio 5.4 + JWT interceptor |
| Backend | Node.js 20, Express 4.18 |
| Database | MongoDB Atlas, Mongoose 8 |
| Authentication | JWT (RS256), Firebase Auth |
| AI | OpenAI GPT-4o |
| Push Notifications | Firebase Cloud Messaging |
| Deployment | Railway / Render |
| Containerization | Docker + Docker Compose |
| Security | Helmet, mongo-sanitize, bcrypt, rate-limit |
| Logging | Winston |
| Animations | flutter_animate, shimmer |

---

*Built with ❤️ for history lovers everywhere. May your streak never break.*
