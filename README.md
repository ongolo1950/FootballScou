# FootballScout Global
A verified digital football talent platform connecting players, clubs, agents, and scouts.

## Tech Stack
- Framework: Next.js 16 (App Router)
- Language: TypeScript
- Styling: Tailwind CSS + shadcn/ui
- Backend: Supabase (PostgreSQL, Auth, Storage)

## Local Setup
1. `npm install`
2. Create `.env.local` with:
   - NEXT_PUBLIC_SUPABASE_URL
   - NEXT_PUBLIC_SUPABASE_ANON_KEY
3. Run migrations in Supabase
4. `npm run dev`
5. Open http://localhost:3000
