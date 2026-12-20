# ViViD's AI Lab

The public website for ViViD's AI Lab, a creative technology studio building AI-powered business applications and interactive games.

**Live properties**

- Firebase Hosting: [vividslab.web.app](https://vividslab.web.app)
- Cloudflare Pages: [vividslab.pages.dev](https://vividslab.pages.dev)
- Cloudflare Worker: [web.vividslab.workers.dev](https://web.vividslab.workers.dev)
- Vercel: [vividslab.vercel.app](https://vividslab.vercel.app)
- Render: [vivids-lab.onrender.com](https://vivids-lab.onrender.com)
- GitHub Pages: [vividslab.github.io/Public](https://vividslab.github.io/Public/)

## Project contents

This is a static site: HTML, CSS, JavaScript, and image assets are served directly, with no build step or package installation required.

| Path | Purpose |
| --- | --- |
| `index.html` | Main landing page and Policies Suite links |
| `styles.css` | Responsive site and policy-page styles; Montserrat typography |
| `script.js` | Navigation, reveal effects, and hero interaction |
| `assets/` | Supplied logo and banner images plus web-sized copies used by the site |
| `suite/` | The Policies Suite index |
| `policies/` | Individual policy documents |
| `.github/workflows/github-pages.yml` | GitHub Pages build and deployment |
| `.github/workflows/deploy.yml` | Concurrent deployments to other hosting providers |

## Run locally

From the repository root, start a local static server:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). A local server is recommended instead of opening `index.html` directly, so relative navigation and assets behave as they do when hosted.

## Policies

The suite landing page is at `suite/`. Each policy has its own directory under `policies/`:

- Disclaimer
- Terms of Service
- Privacy Policy
- Cookies
- Payments
- Refunds
- Disputes
- Compliance
- Support

Review policy wording against applicable law and business operations before relying on it as legal advice.

## GitHub Pages deployment

The workflow in `.github/workflows/github-pages.yml` publishes the repository root to GitHub Pages whenever a commit is pushed to `main`. It can also be started manually from the repository's **Actions** tab using **Deploy to GitHub Pages**. Since `Public` is a project repository, the expected URL is `https://vividslab.github.io/Public/`; internal links use relative paths so the site works under that subpath.

To enable deployment:

1. Open the public `vividslab/Public` repository on GitHub.
2. Go to **Settings → Pages**.
3. Set the build and deployment source to **GitHub Actions**.
4. Ensure Actions are allowed to use the `github-pages` environment.
5. Push to `main` or run the workflow manually; check the Actions run for the published URL.

No deployment credentials are required by the GitHub Pages workflow. The initial Pages settings step must be completed by a repository administrator.

## Other deployment targets

`.github/workflows/deploy.yml` also deploys to Firebase Hosting, Cloudflare Pages, a Cloudflare Worker with static assets, Vercel, and Render. Add the corresponding credentials under **Settings → Secrets and variables → Actions** before enabling those jobs:

| Secret | Provider |
| --- | --- |
| `FIREBASE_SERVICE_ACCOUNT` | Firebase Hosting service-account JSON |
| `CLOUDFLARE_API_TOKEN` | Cloudflare API token |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare account ID |
| `CLOUDFLARE_PAGES_PROJECT` | Optional Pages project name; defaults to `vividslab` |
| `VERCEL_TOKEN` | Vercel access token |
| `VERCEL_ORG_ID` | Vercel team or account ID |
| `VERCEL_PROJECT_ID` | Vercel project ID |
| `RENDER_DEPLOY_HOOK_URL` | Render deploy-hook URL |

The Firebase project is configured as `vividslab`; the Vercel action uses the repository's configured Vercel project IDs. Verify project settings, service-account permissions, and provider project names before relying on automated production deployments. Each provider job runs independently, so a failed provider deployment does not prevent the others from running.

## Brand assets

The original uploaded logo and banner files are retained in `assets/` alongside web-ready copies used by the site:

- `assets/logo.png`
- `assets/logo-mini.png`
- `assets/banner.jpg`

Replace these copies when updating the published brand artwork.
