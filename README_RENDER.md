Render deployment

1) Create a Render account and create a new Web Service.
2) Choose "Deploy from Git" and connect your GitHub repository.
3) Set the build command to: `pnpm install` and the start command to `pnpm start`.
4) Alternatively, create an API key and service ID and add them to GitHub secrets:
   - RENDER_API_KEY
   - RENDER_SERVICE_ID
5) The GitHub Action `.github/workflows/deploy-render.yml` will deploy on push to `main`/`master` if the secrets are set.
