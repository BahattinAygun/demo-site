# Vonk & Vuur (demo): project rules

## What this is
- A fictional demo website for a stove shop. Not a real business. Learning project and sales showcase.
- Site language: Dutch (Flemish).

## Stack
- Astro, static output only.
- No other frameworks, UI libraries or client-side JavaScript unless Bahattin asks for it.

## Pages (current scope)
- Home, Onderhoud (maintenance), Contact.
- No product catalog or product pages (parked until 2027).

## Content rules
- Everything is fictional: names, addresses, phone numbers, email addresses.
- Use example.com for email and web addresses. Use clearly fake phone numbers.
- No real brands, logos, shop names or photos. Never copy text or images from any real website.
- Images: simple placeholders or own SVG drawings only.
- Every page has a footer note: "Demowebsite - fictieve onderneming".

## No external connections
- No analytics, trackers, external fonts, external scripts, maps or embeds.
- The contact form sends nothing; it only shows a demo message.

## Safety
- Do not add, remove or update npm packages without asking first.
- Never create or commit .env files or secrets. Never change .gitignore to allow them.
- Never push. Never commit unless Bahattin asks.

## Before saying a task is done
- Run: npm run build. Fix all errors.
- Explain what changed in a few plain sentences, and list the changed files.

## Working style (lessons from PR #3)
- Work on a new branch from main, with a clear name.
- One command per step. Never chain commands with && or ;.
- Edit files with your normal edit tool, never with sed or other shell rewriting, so every change is visible as a diff.
- If you think the request should be done differently, ask first before changing course.
- Do not edit protected files (see .github/CODEOWNERS) unless the task explicitly asks for it.

<!-- gitgate test, will be closed -->
