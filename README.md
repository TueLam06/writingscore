# writingscore

A web app for small IELTS classes (10 to 50 students). Teachers set Writing tasks, students hand in a photo of their handwritten essay or type it, and an AI model gives a first grade that the teacher reviews before the student sees the final band.

It runs locally and has not been deployed yet. Some parts are still in progress (see [Status](#status)).

## How a submission goes

1. The teacher creates an assignment: Academic Task 1 (with a chart or diagram image), General Task 1 (a letter) or Task 2, with a due date.
2. The student uploads up to 6 photos of handwritten pages, or types the essay. Photos are converted to JPEG (HEIC from iPhones included) and resized to at most 2000 px.
3. The AI transcribes the handwriting and marks words it could not read clearly. The student checks the transcript next to the photos and fixes only what the AI misread.
4. The AI grades the essay on the four IELTS criteria: a band for each, comments in Vietnamese, errors highlighted in the text, and a rewrite at about band 7.5.
5. The teacher sees the original photos, a warning if the student changed the transcript after OCR, and confirms the final overall band with a comment.

## How grading works

The model does not choose a band freely. Grading is split into two calls with code in between:

1. **Collect facts.** The model lists what it finds in the essay: errors with their exact text, complex structures, less common vocabulary, and how far the task is answered (question type and required parts for Task 2, overview and key features for Task 1).
2. **Compute ranges in code.** `server/prompts/bands.js` counts those facts, plus word count, and turns them into an allowed band range for each criterion, based on the public IELTS Writing band descriptors. The thresholds are my own reading of the descriptors and have not been calibrated on enough marked essays yet.
3. **Pick a band inside the range.** The second call gets the essay and the computed ranges, chooses a band within each range and writes the feedback. If it returns a band outside the range, the server clamps it and logs the change.

The server calculates the overall band itself, and drops any error whose quoted text does not appear in the essay.

Both calls use structured output. The app tries Claude first (`claude-haiku-5-5` by default) and falls back to Gemini if the call fails. With no API key it runs in demo mode and returns sample results.

`eval/run.mjs` runs essays that already have an examiner or teacher band through the same pipeline (OCR included) and prints the mean absolute difference, whether the AI grades high or low, how many essays land within 0.5 band, and the API cost. The marked essays themselves are copyrighted or belong to students, so they are not in the repo.

## Accounts and access

- Email and password login with JWT, passwords hashed with bcrypt, rate limits on login, registration and password change.
- Three roles: student, teacher and admin. People can register as a student or teacher; the admin account is created from environment variables on startup and can change other users' roles.
- The server reads the user's role from the database on each request instead of trusting the token. Students can only see and edit their own submissions, and the student ID always comes from the token.

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, Vite 6 |
| Backend | Node.js 24, Express 4 (ES modules), multer, heic-convert, @napi-rs/canvas |
| Database | PostgreSQL on Neon, `pg` with hand-written SQL; grades and OCR results stored as JSONB |
| AI | Anthropic SDK (Claude), Google Gen AI SDK (Gemini) |

## Project structure

```
server/
  index.js           starts the server, creates tables, mounts routes
  ai.js              OCR and grading calls, provider fallback, demo mode
  prompts/           grading prompts and the band-range code (bands.js)
  routes/            auth, users, assignments, submissions
  middleware/        login check, roles, rate limits
  db/                connection, row mapping, schema.sql
  images.js          upload handling and image normalisation
client/src/
  pages/             teacher and student screens
  components/        sidebar, assignment form, grade view
  lib/               API client, auth context, formatting, error highlighting
eval/                compares AI bands with examiner bands
```

## Running locally

Requirements: Node.js 24 and a PostgreSQL database (a free [Neon](https://neon.tech) project works).

```bash
npm install
cp .env.example .env    # fill in DATABASE_URL and JWT_SECRET at least
npm run build
npm start               # http://localhost:3000
```

- Set `ADMIN_EMAIL` and `ADMIN_PASSWORD` to get an admin account.
- Add `ANTHROPIC_API_KEY` or `GEMINI_API_KEY` to grade with a real model. Without either, the app stays in demo mode.
- The server only serves the built client. While working on the UI, run `npm start` and `npm run dev` together and open http://localhost:5173.

## Status

Not done yet:

- Classes (teachers create a class, students join with a code) are being built and are not in this branch.
- Speaking practice is hidden from the UI because it is not reliable yet. The old page and API are still in the code.
- No email verification or password reset.
- Uploaded images are stored on the server's disk, not in cloud storage.
- There are no automated tests. Changes have been checked with a scripted API run and in the browser.
