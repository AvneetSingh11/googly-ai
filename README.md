# Googly AI

An Akinator-style cricket guessing game. Think of a player, team or match, and the AI asks up to 15 questions to work out what you picked. It changes personality as the game goes on, and your results go on a leaderboard.

## Features

- **Three categories**: player, team or match
- **15-question game loop** with a live confidence meter and automatic guess once confidence passes 90%
- **AI personas**: analyst, entertainer, cocky, panicked and dramatic, chosen from turn number and confidence
- **Deduction engine** that tracks answers and eliminates candidates
- **Sign-in and leaderboard** using Firebase Authentication and Firestore
- Animated UI with glassmorphism cards and video backgrounds

## Tech stack

Next.js (App Router), React, TypeScript, Tailwind CSS, Framer Motion, Google Gemini (`@google/generative-ai`), Firebase.

## Getting started

```bash
git clone https://github.com/AvneetSingh11/googly-ai.git
cd googly-ai
npm install
```

Create `.env.local`:

```
GEMINI_API_KEY=
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=
```

Then run `npm run dev` and open http://localhost:3000.

## Project structure

- `src/app/`: pages (`/`, `/play`, `/leaderboard`) and API routes (`/api/game`, `/api/analytics`)
- `src/game-engine/`: game state, deduction logic, cricket dataset
- `src/ai/`: Gemini client and persona prompts
- `src/firebase/`: auth and Firestore helpers
- `src/components/`: game, leaderboard, layout and UI components
