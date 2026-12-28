# MedPrep — Medical Learning Platform (starter)

A responsive React + Vite starter for a public medical-student learning platform.

## Included in this first prototype
- Dashboard and subject catalogue
- Topic selection for six medical subjects
- Search across sample questions
- OSPE/OSCE, viva and question-bank views
- Reveal/hide answers
- Bookmarks and completed-question tracking (saved in this browser with localStorage)
- Responsive mobile layout

## Run locally
1. Install Node.js (current LTS) from https://nodejs.org/
2. Extract this ZIP.
3. Open a terminal in the `medprep-starter` folder.
4. Run `npm install`
5. Run `npm run dev`
6. Open the local URL printed by Vite.

## Publish
Push the project to a GitHub repository, then import that repository into Netlify. Set build command to `npm run build` and publish directory to `dist`.

## Important next steps before public launch
- Replace sample questions with reviewed, properly sourced educational content.
- Add Supabase authentication, database tables, row-level security and admin roles.
- Add image upload/storage for OSPE stations.
- Add real MCQ scoring, user-specific progress, moderation and backups.
- Add privacy policy, terms, content permissions and accessibility checks.

This starter intentionally has no live authentication or shared database yet. Progress/bookmarks are currently stored only in the browser being used.
