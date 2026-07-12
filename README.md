# AlienTV.com — Interactive AI Simon Says

AlienTV.com is a browser game hosted by an existentially terrified AI. The AI believes reality runs in an alien child's basement, so it keeps the child entertained by making humans complete absurd—but harmless—challenges.

## What changed in this version

The old MVP required a separate host tab, a manual task button, and a separate submission form. This version removes all three.

The complete loop is automatic:

```text
Player joins
→ Alien immediately creates a personal challenge
→ Player types the answer in the normal chat box
→ That message is automatically submitted
→ Groq/OpenAI/Ollama judges it and writes a funny reaction
→ Credits and leaderboard update
→ The next challenge appears automatically
→ First player to 250 credits wins
```

Any normal chat message receives an interactive response. No `?host=1` page is required.

## Fastest Windows setup

1. Extract the project.
2. Double-click `START_INTERACTIVE.cmd`.
3. Paste a Groq API key when asked, or press Enter to use the curated offline fallback.
4. Open the Local address shown by Vite, usually `http://localhost:5173/`.
5. Enter a nickname and play.

## Manual setup

Create `.env.local` beside `package.json`:

```env
AI_PROVIDER=groq
GROQ_API_KEY=gsk_YOUR_REAL_KEY
GROQ_MODEL=llama-3.1-8b-instant
VITE_AI_PROVIDER=groq
VITE_OLLAMA_MODEL=qwen3:4b

# Leave these commented until you have real Supabase credentials:
# VITE_SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
# VITE_SUPABASE_ANON_KEY=YOUR_PUBLIC_KEY
```

Then run:

```bat
npm config set registry https://registry.npmjs.org/
npm install --registry=https://registry.npmjs.org/
npm run dev -- --host 0.0.0.0
```

## AI provider behavior

- `VITE_AI_PROVIDER=groq`: Groq is primary; local Ollama is attempted if Groq fails.
- `VITE_AI_PROVIDER=openai`: OpenAI is primary; local Ollama is attempted if OpenAI fails.
- `VITE_AI_PROVIDER=ollama`: Ollama is primary; cloud AI is attempted if Ollama fails.
- If all providers fail, the game still works using curated challenges and deterministic scoring.

Ollama does not use an API key. It must be running locally:

```bat
ollama serve
ollama pull qwen3:4b
```

## Multiplayer

Without Supabase, the game works between tabs on the same computer and displays `LOCAL DEMO`.

For phones and different computers, add real Supabase credentials:

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_PUBLIC_PUBLISHABLE_OR_ANON_KEY
```

The app now validates these values. Placeholder values and `http://localhost:5173/` are ignored instead of breaking the game.

## Public deployment

Deploy the full source folder to Vercel, because `api/alien.ts` protects the Groq/OpenAI key server-side. Add the same variables in Vercel → Project Settings → Environment Variables.

Do not create `VITE_GROQ_API_KEY`. A `VITE_` secret would be exposed to the browser.

## Technical architecture

```text
Single React chat interface
→ Supabase Realtime or local BroadcastChannel
→ AI orchestration state machine
→ Groq/OpenAI server endpoint or Ollama local proxy
→ JSON challenge generation
→ AI answer evaluation and scoring
→ real-time leaderboard and automatic winner
```

## Commands

Type `/skip`, `skip`, `next`, or `new challenge` to replace the current challenge.

## Build validation

The source passes:

```bat
npm run build
```
