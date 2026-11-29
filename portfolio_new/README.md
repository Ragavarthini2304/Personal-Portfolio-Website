# Personal Portfolio — Netlify + Neon PostgreSQL

Static frontend (`static/`) + one serverless API function (`netlify/functions/api.mjs`)
+ Neon PostgreSQL. Netlify cannot run Flask, so the API is written in JavaScript;
the frontend and database schema are unchanged.

## Project layout
```
static/                    index.html, admin.html, style.css, script.js
netlify/functions/api.mjs  API: /api/projects, /api/contact, /api/messages, /api/health
netlify.toml               Netlify config (publish dir, functions dir, /admin route)
package.json               Dependency: @neondatabase/serverless
schema.sql                 Creates tables + seeds the 3 projects (run once in Neon)
.env.example               Template for local environment variables
```

## Troubleshooting
| Symptom | Likely cause |
|---|---|
| `/api/projects` returns 503 | `DATABASE_URL` missing/wrong, or `schema.sql` not run. Check **Logs → Functions → api** |
| Projects show but contact form fails | Same as above (tables missing) or env var not applied: redeploy |
| `/api/...` returns the HTML homepage or 404 | `netlify.toml` not at repo root, or function file not in `netlify/functions/` |
| Build error: cannot find `@neondatabase/serverless` | `package.json` not at repo root |
| "Wrong admin key" | `ADMIN_KEY` in Netlify differs from what you typed (redeploy after changing it) |
| Connection error mentioning `channel_binding` | Remove `&channel_binding=require` from `DATABASE_URL` |
# Personal Portfolio Website

🌐 **Live Website:** # Personal Portfolio Website
https://main--portfolio-new-website.netlify.app/
