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
