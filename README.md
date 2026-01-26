# Chronicler

AI-driven changelog generator that turns Git history into readable release
notes.

## What it does

- Connects to GitHub repositories
- Groups commits into releases and project updates
- Produces a public changelog page
- Provides an admin UI for review and edits

## Demo

https://chronicler-lake.vercel.app

## Getting Started

1. Clone the repository
   ```bash
   git clone https://github.com/goosewin/chronicler.git
   cd chronicler
   ```
2. Install dependencies
   ```bash
   bun install
   ```
3. Set up environment variables
   ```bash
   cp .env.example .env.local
   ```
4. Set up the database
   ```bash
   bun db:push
   ```
5. Run the development server
   ```bash
   bun dev
   ```

## Environment Variables

```env
OPENAI_API_KEY=
DATABASE_URL=
BETTER_AUTH_SECRET=
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
NEXT_PUBLIC_BASE_URL=http://localhost:3000
VERCEL_TEAM_ID=
VERCEL_PROJECT_NAME=
VERCEL_TOKEN=
```

## Commands

```bash
bun dev
bun run build
bun start
bun lint
bun format
bun db:generate
bun db:migrate
bun db:push
bun db:studio
```

## Tech Stack

- Next.js (App Router)
- Neon (Postgres) + Drizzle ORM
- BetterAuth
- Vercel AI SDK + OpenAI
- Tailwind CSS + shadcn/ui

## License

MIT © Dan Goosewin
