# CloudMark — Cloud Bookmark Manager
> **“Your bookmarks. Everywhere. Organized.”**

CloudMark is a production-ready, modern, responsive personal cloud bookmark manager built with Next.js 14+, TypeScript, Tailwind CSS, and Supabase / PostgreSQL. It blends the instant speed of browser bookmarks with the rich organization of Pocket, Raindrop.io, and a lightweight personal knowledge management tool.

---

## 🌟 Key Features

### 1. Smart Link Saving & Metadata Extraction
- **SSRF-Protected Scraper**: Server-side metadata extraction endpoint (`/api/metadata`) retrieves page titles, OpenGraph preview images, favicons, descriptions, and domains with private IP guards and timeouts.
- **Duplicate Detection**: Automatically normalizes URLs (cleaning tracking params, protocol canonicalization, trailing slash removal) and prompts with conflict resolution options (*View existing*, *Save anyway*, *Cancel*).
- **Personal Notes & Annotations**: Add rich multiline personal markdown notes and documentation pointers to each bookmark.

### 2. Multi-Dimensional Organization
- **Custom Collections**: Create color-coded collections with customizable icons, descriptions, and public/private visibility.
- **Tags Engine**: Assign multi-tags per bookmark with instant search and renaming capabilities.
- **Favorites & Archive**: Star links for quick access or archive older resources without permanently deleting them.
- **Grouping & Timelines**: Recent page automatically groups links by *Today*, *Yesterday*, *This week*, and *Earlier*.

### 3. Advanced Search & Command Palette (`Cmd/Ctrl + K`)
- **Global Hotkey Palette**: Instant search across titles, URLs, descriptions, notes, tags, and collections.
- **Search Operators & Syntax Parser**:
  - `tag:react` or `tag:coding`
  - `collection:development` or `collection:"Design Resources"`
  - `domain:github.com`
  - `favorite:true` or `favorite:false`
  - `archived:true`
  - Free-text keywords (e.g. `react tag:coding domain:github.com`)

### 4. 3 Dynamic Bookmark View Modes
- **Grid View**: Responsive visual cards with preview thumbnails, tags, and action menus.
- **List View**: Clean, compact rows ideal for scanning large libraries.
- **Compact View**: High-density table mode for power users.

### 5. Browser Import & Export Wizard
- **Import**: Supports standard Netscape HTML bookmark files exported from Chrome, Safari, Firefox, Edge, or Brave. Analyzes duplicates, valid links, and folder hierarchy.
- **Export**: Export all bookmarks, favorites, or specific collections into **Netscape HTML**, formatted **JSON**, or **CSV** spreadsheets.

### 6. Public Collection Sharing (`/share/[slug]`)
- Publish curated resource lists or reading lists to share with friends, teams, or the public with clean cards, direct launch links, and built-in search.
- Private bookmarks and notes remain strictly protected and isolated.

### 7. Dual-Mode Persistence Architecture
- **Instant Demo / Local Storage Mode**: Works 100% out of the box with zero external configuration needed! Pre-seeded with realistic sample bookmarks (GitHub, Figma, MDN, Notion, OpenAI, React, Tailwind CSS, YouTube, etc.).
- **Supabase Cloud PostgreSQL Mode**: Full PostgreSQL database schema, Row Level Security (RLS), Supabase Auth, and real-time synchronization when environment variables are supplied.

---

## 🛠️ Technology Stack

- **Framework**: Next.js 14+ (App Router)
- **Frontend**: React 18, TypeScript, Tailwind CSS, Lucide React icons
- **Validation**: Zod schema validation
- **Database & Auth**: PostgreSQL / Supabase with Row Level Security (RLS)
- **Styling**: Tailored SaaS color tokens (`#4F46E5` primary, `#F8FAFC` background, dedicated dark slate palette)

---

## 🚀 Getting Started

### 1. Prerequisites
- Node.js `v18.17.0` or later
- npm or pnpm

### 2. Installation
```bash
# Clone or navigate to the directory
cd cloudmark

# Install dependencies
npm install
```

### 3. Environment Configuration (Optional)
Copy `.env.example` to `.env.local`:
```bash
cp .env.example .env.local
```

If connecting to a live Supabase instance, fill in your Supabase credentials:
```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-here
```
*(If left empty, CloudMark automatically operates in resilient local storage / demo mode with sample data).*

### 4. Run Development Server
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) with your browser.

---

## 💾 Database Schema & Migrations

The database migration and seed files are located in `supabase/`:

- **Migration**: [`supabase/migrations/20240101000000_cloudmark_schema.sql`](supabase/migrations/20240101000000_cloudmark_schema.sql)
  - Tables: `profiles`, `collections`, `bookmarks`, `tags`, `bookmark_tags`, `bookmark_visits`
  - Indexes on `user_id`, `collection_id`, `is_favorite`, `domain`, `created_at`
  - Row Level Security (RLS) policies for user data isolation
  - Automatic profile creation trigger on signup
- **Seed Script**: [`supabase/seed.sql`](supabase/seed.sql)

To apply migrations to your Supabase project:
```bash
npx supabase db push
# or copy and paste the SQL script into the Supabase SQL Editor
```

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Description |
| :--- | :--- |
| **`Cmd / Ctrl + K`** | Open Global Search & Command Palette |
| **`Cmd / Ctrl + B`** | Add New Bookmark Modal |
| **`Esc`** | Close active modal or menu |
| **`G` then `A`** | Navigate to All Bookmarks |
| **`G` then `F`** | Navigate to Favorites |
| **`G` then `R`** | Navigate to Recent Bookmarks |
| **`?`** | Open Keyboard Shortcuts Cheat Sheet |

---

## 🧪 Testing

Run the automated test suite:
```bash
npm test
```
Includes unit tests for:
- Search syntax parser (`tag:`, `collection:`, `domain:`, `favorite:`)
- SSRF protection & URL normalization
- Netscape HTML bookmark parsing & export serialization

---

## 📦 Production Build

```bash
npm run build
npm start
```

---

## 🚢 Deployment

### Deploy to Vercel
1. Push your repository to GitHub / GitLab.
2. Import the project into [Vercel](https://vercel.com).
3. Set the environment variables `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`.
4. Deploy!
