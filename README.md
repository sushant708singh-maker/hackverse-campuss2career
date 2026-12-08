# Campus2Career AI — From First Year to First Job

A College Employability Intelligence Platform built for the **Smart Campus** theme. Connects structured student career development (roadmaps, PDF resume intelligence, company preparation, mock interviews) with privacy-preserving Training & Placement Officer (TPO) skill-gap analytics.

## Tech Stack
- **Frontend:** React, TypeScript, Vite, Tailwind CSS, Lucide Icons, React Router, Recharts, React Hook Form + Zod
- **Backend:** Node.js, Express, TypeScript, Multer, `pdf-parse`, JWT auth, Zod validation
- **Database & Storage Ready:** Supabase PostgreSQL migrations (`supabase/migrations/`) with Row Level Security (RLS) & private resume bucket policies + Controlled Demo Mode fallback when credentials are omitted
- **AI Abstraction:** Provider-agnostic service layer (`server/src/services/ai/`) prepared for future Gemini API integration (`GEMINI_API_KEY`)

## Demo Accounts (Controlled Demo Mode)
| Role | Email | Password | Scope |
|---|---|---|---|
| **Student** (B.Tech AIML Year 1) | `student@demo.edu` | `DemoStudent@123` | Demo Institute of Technology |
| **Student** (B.Tech CSE Year 3) | `ananya@demo.edu` | `DemoStudent@123` | Demo Institute of Technology |
| **TPO** | `tpo@demo.edu` | `DemoTPO@123` | Demo Institute of Technology |
| **Admin** | `admin@demo.edu` | `DemoAdmin@123` | Platform-wide |

## Local Development
1. Copy `.env.example` to `.env` if you want to customize ports or connect Supabase/Gemini.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Run both API (`http://localhost:4000`) and Web (`http://localhost:5173`):
   ```bash
   npm run dev
   ```
4. Run automated backend API & RBAC security tests:
   ```bash
   npm test
   ```
5. Build both server and client:
   ```bash
   npm run build
   ```

## Enabling Supabase & Gemini Later
1. Run `supabase/migrations/001_initial_schema.sql`, `002_rls_policies.sql`, and `supabase/seed.sql` in your Supabase SQL Editor.
2. Create a **private** Supabase Storage bucket named `private-resumes`.
3. Set `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, and `GEMINI_API_KEY` in backend `.env` (never expose service-role or Gemini keys with `VITE_`).
