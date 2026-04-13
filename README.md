# scrollbar website

Static website ready for Vercel deployment.

## Deploy to Vercel

Run these commands in this project folder:

```bash
# Install Node (if needed, macOS)
brew install node

# Install Vercel CLI
npm i -g vercel

# Login to Vercel
vercel login

# Deploy production
vercel --prod
```

During first deploy prompts:
- Set up and deploy? `Y`
- Link to existing project? `N` (for first deploy)
- Project directory: `./`

## Project structure

- `index.html` - main page
- `assets/` - local media bundle (images, videos, cursor, background)
- `vercel.json` - static hosting config and cache headers
- `.vercelignore` - excludes local system files from deploy
