# LunarAnime Manga Uploader

## Overview

This is a full-stack web application for managing manga upload jobs to the LunarAnime platform. The system provides a dashboard interface where users can configure and monitor automated manga scraping/uploading jobs. It scrapes manga content from bato.ing and uploads chapters to the LunarAnime API.

The application consists of:
- A React frontend with a developer-tool aesthetic dashboard
- An Express.js backend API for job management
- A Python scraper that runs as a background process for each job
- PostgreSQL database for persistent job storage

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight React router)
- **State Management**: TanStack React Query for server state
- **Styling**: Tailwind CSS with shadcn/ui component library
- **Animations**: Framer Motion for smooth transitions
- **Build Tool**: Vite with hot module replacement

The frontend follows a component-based architecture with:
- Pages in `client/src/pages/`
- Reusable UI components in `client/src/components/ui/` (shadcn/ui)
- Custom components in `client/src/components/`
- Hooks in `client/src/hooks/`

### Backend Architecture
- **Framework**: Express.js 5 with TypeScript
- **Database ORM**: Drizzle ORM with PostgreSQL
- **Process Management**: Child process spawning for Python scraper jobs
- **Development Server**: Vite middleware integration for HMR

Key patterns:
- API routes defined in `server/routes.ts`
- Database access through `server/storage.ts` with repository pattern
- Shared types and schemas in `shared/` directory
- Type-safe API contracts using Zod schemas in `shared/routes.ts`

### Python Scraper
- Located in `server/scraper.py` with wrapper in `server/wrapper.py`
- Uses Selenium for browser automation (headless Chrome)
- Handles image downloading, processing, and API uploads
- Spawned as child process per job, with stdout/stderr captured as logs

### Data Storage
- **Database**: PostgreSQL via Drizzle ORM
- **Schema**: Single `jobs` table with config (JSONB), status, and logs array
- **Migrations**: Drizzle Kit for schema management (`db:push` command)

### Build System
- Custom build script in `script/build.ts`
- Bundles server with esbuild, client with Vite
- Output to `dist/` directory with server as `index.cjs`

## External Dependencies

### Database
- **PostgreSQL**: Primary data store, connection via `DATABASE_URL` environment variable
- **Drizzle ORM**: Type-safe database queries and schema management
- **connect-pg-simple**: Session storage (available but may not be actively used)

### External APIs
- **LunarAnime API** (`api3.lunaranime.ru`): Target platform for manga uploads
- **bato.ing**: Source website for manga scraping

### Python Dependencies (for scraper)
- Selenium WebDriver with Chrome
- Pillow (PIL) for image processing
- BeautifulSoup for HTML parsing
- PyCryptodome for AES decryption
- Requests with retry logic

### Frontend Libraries
- Full shadcn/ui component set with Radix UI primitives
- TanStack React Query for data fetching
- React Hook Form with Zod validation
- date-fns for date formatting
- Lucide React for icons

### Development Tools
- Replit-specific Vite plugins (error overlay, cartographer, dev banner)
- TypeScript with strict mode
- Path aliases configured (`@/`, `@shared/`, `@assets/`)