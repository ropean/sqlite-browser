# SQLite Browser

A lightweight, client-side SQLite database viewer that runs entirely in the browser — no server, no install.

## Features

- **Open** `.sqlite` / `.db` / `.sqlite3` files via drag-and-drop or file picker
- **Browse** tables and views with pagination, sorting, column filters, and full-text search
- **Edit** cells inline; add rows; batch-delete rows; add columns via `ALTER TABLE`
- **SQL Editor** with history and CSV export
- **Schema panel** showing columns, types, indexes, and `CREATE` statement
- **i18n** — English (default) and 简体中文, toggleable in the toolbar
- **Mobile** — responsive layout with collapsible sidebar

## Local preview

No npm required — uses Node.js built-in modules only:

```bash
node serve.js          # http://localhost:3000
node serve.js 8080     # custom port
```

## Deploy to Cloudflare Pages

**Option A — Dashboard**

1. Push this repo to GitHub
2. Go to [Cloudflare Pages](https://pages.cloudflare.com) → Create a project → Connect GitHub
3. Build command: *(leave empty)*  Output directory: `.`

**Option B — CLI**

```bash
npx wrangler pages deploy .
```

## Stack

- [sql.js](https://github.com/sql-js/sql.js) — SQLite compiled to WebAssembly
- [Hanken Grotesk](https://fonts.google.com/specimen/Hanken+Grotesk) + [Source Code Pro](https://fonts.google.com/specimen/Source+Code+Pro) via Google Fonts
- Zero build step, zero runtime dependencies
