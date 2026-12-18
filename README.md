# Vercel Portfolio Starter

A responsive portfolio website built with Next.js App Router and plain CSS. It is ready to deploy on Vercel.

## Run locally

1. Install Node.js (LTS).
2. Open this project folder in a terminal.
3. Run `npm install`.
4. Run `npm run dev`.
5. Open http://localhost:3000.

## Deploy to Vercel

### Option A: GitHub (recommended)
1. Create a GitHub repository and upload these project files.
2. Sign in at https://vercel.com and choose **Add New → Project**.
3. Import your GitHub repository.
4. Vercel should detect Next.js automatically. Keep the default build settings.
5. Click **Deploy**.

### Option B: Vercel CLI
1. Install the Vercel CLI: `npm i -g vercel`
2. From this folder run `vercel`
3. Follow the prompts. For production deployment run `vercel --prod`.

## Personalize before publishing

- In `app/page.js`, replace **Your Name**, `YN`, the intro/about copy, project titles, descriptions, tags, and skills.
- Change `hello@example.com` to your real contact email.
- Add your actual GitHub, LinkedIn, and project URLs.
- In `app/layout.js`, update the page title and description for SEO.
- If a project has a live URL, replace its `link: "#contact"` value with that URL.

This starter uses no database or environment variables; the project content is stored in `app/page.js`, so it deploys simply and quickly.
