# GitHub Actions CI Pipeline Project

A small Node.js app with a GitHub Actions workflow that builds the app and runs
its automated tests on every push and pull request to `main`.

## Pipeline structure
The workflow is in `.github/workflows/ci.yml` and has one job, **Build and Test**,
running on a GitHub-hosted `ubuntu-latest` runner.

| Step | Purpose |
|---|---|
| Checkout repository | `actions/checkout` copies the source code onto the runner |
| Set up Node.js | `actions/setup-node` installs Node 20 and caches npm dependencies |
| Install dependencies | `npm ci` installs exactly what `package-lock.json` specifies |
| Build | `npm run build` creates the `dist/` folder |
| Run tests | `npm test` runs 5 unit tests; the job fails if any test fails |
| Use secret | Reads the encrypted secret `DEPLOY_TOKEN`; its value is masked in logs |
| Upload build artifact | Saves `dist/` so it can be downloaded from the run page |

## Triggers
- `push` to `main`
- `pull_request` targeting `main`

## Run locally
Requires Node.js 18 or newer.
```bash
npm ci
npm run build
npm test
```

## Secrets
The workflow reads a repository secret named `DEPLOY_TOKEN`
(Settings > Secrets and variables > Actions).

## Caching
`setup-node` with `cache: npm` stores downloaded dependencies between runs,
so later runs install faster.

## Documentation
See [docs/workflow-notes.md](docs/workflow-notes.md) for setup notes, evidence and troubleshooting.

