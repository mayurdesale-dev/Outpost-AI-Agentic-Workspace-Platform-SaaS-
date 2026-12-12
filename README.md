Outpost — Agentic Workspace Platform
Outpost is an AI-powered collaborative workspace where users can work with an AI agent, create and edit documents, and build diagrams on an interactive canvas. Team members can collaborate in real time across shared workspaces.
Features
- AI-powered workspace: Chat with an AI agent that can work with both the document and canvas.
- Interactive canvas: Create and edit diagrams, including ERD-style database tables and relationships.
- Collaborative documents: Write structured documents with real-time editing and live cursors.
- Real-time canvas collaboration: Collaborate with teammates on a shared canvas.
- Team workspaces: Organize workspaces using team and personal accounts.
- Workspace dashboard: Create workspaces from text or voice prompts and manage them from a dashboard.
- Kanban-style organization: View and organize workspaces with drag-and-drop.
- Sharing and export: Share read-only workspace links and export documents and canvases as PDFs.
- Subscription plans: Support plan-based usage limits and team subscriptions.
Technology Stack
Area	Technologies
Framework	Next.js (App Router)
Language	TypeScript
Authentication and organizations	Clerk
Database	Supabase (PostgreSQL)
ORM	Prisma
AI integration	Vercel AI SDK, Google Gemini
Canvas	tldraw
Document editor	BlockNote
Real-time collaboration	Yjs, Supabase Realtime, tldraw sync
UI	Tailwind CSS, shadcn/ui


Getting Started
Prerequisites
- Node.js 22 or later
- npm
- A Clerk account
- A Supabase project
- A Google AI Studio API key
1. Clone the repository
git clone https://github.com/piyush-eon/agentic-workspace-saas.git
cd agentic-workspace-saas
2. Install dependencies
npm install
The install process also generates the Prisma client.
3. Configure environment variables
Copy the example environment file:
cp .env.example .env
Add the required values to .env:
Variable	Purpose
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY	Clerk publishable key
CLERK_SECRET_KEY	Clerk secret key
DATABASE_URL	Supabase pooled database connection string
DIRECT_URL	Supabase direct database connection string
NEXT_PUBLIC_SUPABASE_URL	Supabase project URL
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY	Supabase publishable key
GOOGLE_GENERATIVE_AI_API_KEY	Google Gemini API key
NEXT_PUBLIC_TLDRAW_LICENSE_KEY	Optional tldraw license key for development; required for production use without the watermark


Use the .env.example file as the source of truth for the exact configuration expected by the application. Never commit real API keys or secrets.
4. Apply database migrations
npx prisma migrate deploy
5. Start the development server
npm run dev
Open http://localhost:3000 in your browser.
Available Scripts
Command	Description
npm run dev	Start the development server
npm run build	Build the application for production
npm run start	Start the production server
npm run lint	Run ESLint
npm run seed -- you@email.com [org_id]	Add demo workspaces after signing in


Project Structure
app/
  page.tsx                  Landing page
  (main)/dashboard/         Dashboard and recent workspaces
  (main)/workspaces/        Workspace board
  (main)/workspace/[id]/    Main workspace with document, canvas, and AI agent
  shared/[token]/           Public read-only workspace view
  api/agent/                AI agent API

actions/                    Server actions
components/                 Shared UI components
hooks/                      Custom React hooks
lib/                        AI tools, billing, and collaboration utilities
prisma/                     Database schema and migrations
tldraw-sync/                Canvas synchronization service
public/                     Static assets
Configuration Notes
The application uses Clerk for authentication, organizations, and billing, and Supabase for database and real-time collaboration. Complete the required provider setup and environment configuration before running the application.

For production deployment, configure the canvas sync service and deploy the Next.js application with its environment variables. Refer to the repository's deployment instructions and provider documentation for the latest setup details.
License
This project is distributed under the GNU General Public License v3.0 (GPL-3.0). See the LICENSE file for details.
Note: This README describes the repository's documented features and setup. Review the code and configuration in your own checkout before publishing or claiming individual implementation work.
