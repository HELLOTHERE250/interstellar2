Quick deploy guide

1) Create a GitHub repo and push the project.

2) Configure GitHub secrets (Repository Settings → Secrets):
   - VERCEL_TOKEN
   - VERCEL_ORG_ID
   - VERCEL_PROJECT_ID

3) The included GitHub Action (`.github/workflows/deploy-vercel.yml`) will run on push to `main` or `master` and deploy to Vercel.

Alternative: Deploy via Vercel CLI

- Install Vercel CLI and run:

```
npm i -g vercel
vercel login
vercel --prod
```

Notes:
- The app uses `pnpm` and `pnpm start` to run.
- If you prefer Render/Heroku, use start command `pnpm start` and set up a Web Service there.
