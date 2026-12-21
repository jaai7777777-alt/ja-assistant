# J.A ASSISTANT

J.A ASSISTANT is a browser-based AI workspace connected to Supabase Auth, Postgres, and the `ja-chat` Edge Function.

## Run
Open the GitHub Pages website after deployment, or open `index.html` from a local web server. Authentication uses Supabase email/password. Do not open with a file:// URL if your browser blocks module imports.

## Backend
Supabase project: https://supabase.com/dashboard/project/bsxdqaqcqpfztmbqnfna

The public publishable key is embedded in the browser app, which is expected for Supabase client applications. Database access must remain protected by Row Level Security. Never place a Supabase service-role key or OpenAI API key in this repository.

## Deployment
GitHub Actions builds the static site and deploys it to GitHub Pages on pushes to main.

Expected URL: https://jaai7777777-alt.github.io/ja-assistant/

If Pages is not enabled yet, open **Settings → Pages** and choose **GitHub Actions** as the deployment source. Then inspect the Actions tab.

## Production items still requiring owner configuration
- Add the GitHub Pages URL to Supabase Auth **URL Configuration → Redirect URLs** and set the Site URL.
- Configure custom SMTP in Supabase Auth so confirmation and password-reset emails can reach all users.
- Add `OPENAI_API_KEY` as a secret to the Supabase Edge Function `ja-chat`. Never put this key in the website or GitHub.
- Test sign-up, confirmation, sign-in, password reset, logout, and chat with real email accounts.

This repository is the web app, not an Android APK. Native Android/iOS packaging is a later phase.

<!-- Deployment pipeline verification checkpoint -->
