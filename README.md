# Googly AI

A cricket version of Akinator. Think of a player, a team or a match, and the AI asks up to 15 yes/no style questions to guess it. Games are saved to a leaderboard.

## How the game works

You pick a category (player, team or match) and answer the questions as they come. The app tracks which candidates are still possible and shows a confidence meter. If its confidence goes past 90%, it makes a guess without waiting for all 15 questions.

The AI also changes its personality as the game goes on. It starts as a calm analyst or an entertainer, turns cocky when it's sure, panics late in the game if it's lost, and goes dramatic for the final guess.

Signing in and the leaderboard use Firebase Authentication and Firestore. The questions and guesses come from Gemini.

## Running it

```bash
git clone https://github.com/AvneetSingh11/googly-ai.git
cd googly-ai
npm install
```

Create a `.env.local` file in the project root with your own keys:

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

Then run `npm run dev` and open the address it prints in the terminal.

## Code layout

- `src/app/` has the pages (home, play, leaderboard) and the API routes
- `src/game-engine/` holds the game state, the elimination logic and the cricket dataset
- `src/ai/` has the Gemini client and the persona prompts
- `src/firebase/` has the auth and Firestore helpers
- `src/components/` has the game, leaderboard and UI components

Made with Next.js, React, TypeScript, Tailwind CSS and Framer Motion.
