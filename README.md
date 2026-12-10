# Campus Companion

A student web app for RVCE: chatbot, timetable, events, campus directory, planner, portals and practice quizzes.

Plain HTML, CSS and vanilla JS in a single `index.html`. No build step.

## Run locally
Open `index.html` in a browser, or run `python3 -m http.server` and visit http://localhost:8000.

## Deploy
Static hosting works (Vercel, Netlify, GitHub Pages). Set the publish directory to the repo root.

## Notes
- Replace `your-team-email@example.com` (the `CONTACT_EMAIL` constant) with a real address.
- Quiz generation and progress-report reading used the Claude artifact runtime and need a backend when hosted independently.
- Login uses Clerk (publishable key in `index.html`, public by design). Never commit the Clerk secret key.

Made with love by team altF4.

## Optional: college-notices assistant (n8n RAG)

The Companion answers from the site's own data first, then from the notices snapshot behind the bell.
Only questions neither can answer go to an n8n workflow, and only if you set its URL:

1. In `index.html`, find `const RAG_URL=""` (inside `<script id="rag-js">`) and paste the n8n **production** URL.
2. In n8n the trigger must be reachable from a browser: make the Chat Trigger public (or use a Webhook node), set
   **Allowed Origins (CORS)** to your site, and keep the workflow active.
3. The request body is `{"action":"sendMessage","sessionId":"…","chatInput":"…"}`; the reply is read from `output`, `text`, `answer` or `response`.
4. The URL is public. Never put an API key in it, and rate-limit the workflow.

Leave `RAG_URL` empty to keep the assistant off. The site then behaves as before.
