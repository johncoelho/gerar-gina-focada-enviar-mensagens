# Application Generation Spec

This repository follows this protocol whenever the user asks to create, generate, or build an application.

## Default stack

- Frontend: `HTML + CSS + vanilla JS`
- Backend: `Supabase`
- Database: `PostgreSQL` via Supabase
- Frontend SDK: `@supabase/supabase-js` loaded from `esm.sh`
- Hosting target: `GitHub Pages` or `Surge`

## Hard rules

- Do not use local Flask, FastAPI, Express, Node servers, or tunnels.
- Do not use SQLite as the main database.
- Prefer a static web app with a single `index.html` when possible.
- Use inline `<style>` and `<script>` for self-contained apps unless modular files are clearly needed.
- Use a dark tech-noir visual language with glassmorphism, subtle glow, and responsive layout.
- When persistence is needed, wire the UI to Supabase with the public anon key only.
- Never place secret server keys in the frontend.
- The AppBuilder must provision required Supabase tables/policies before generation when credentials are available.
- The user should not need to manually create tables, paste keys, or configure Supabase after generation.
- Never generate commands or scripts that require interactive console confirmation.
- In PowerShell, always use `-NoProfile -NonInteractive` for automation commands.
- In powershell -NoProfile -NonInteractive, every `Invoke-WebRequest` or `iwr` call must include `-UseBasicParsing`.
- If an operation needs user approval, return a clear message to JARVIS instead of prompting in the terminal.

## Visual direction

- Background: deep dark tones with animated particles or subtle atmosphere.
- Typography: modern sans-serif for UI, monospace accents for status/meta.
- Components: rounded cards, soft borders, frosted surfaces, clear hierarchy.
- Interaction: visible success and error states, hover elevation, loading feedback.

## Data pattern

- For lead/contact-style forms, use a project-specific table name with the pattern `codigo_tabela`, for example `"02928182_leads"` in SQL.
- Every project must use its own Supabase table. Reuse the project code as the prefix so tables never collide across different projects.
- If a legacy shared `leads` table already exists, migrate or copy its rows into the project-specific table on setup, then keep using the project-specific table going forward.
- Prefer simple schemas that are easy to deploy and secure with RLS.
- Include implementation notes in `README.md`; do not leave required setup steps for the user when credentials are available.

## Expected output

- A complete app-ready project.
- `index.html` as the main entry point.
- Optional supporting files only when necessary.
- A project that can be deployed to static hosting without a custom backend.
- The local generator should use Codex CLI, save the files in `D:\sourcecode\<project>`, publish to GitHub Pages, and open the final public URL in the browser.
