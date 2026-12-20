# Workflow Notes

## Setup steps
1. Created the repository and added the app (`src/`, `test/`, `scripts/`, `package.json`, `package-lock.json`).
2. Created `.github/workflows/ci.yml`.
3. Added the repository secret `DEPLOY_TOKEN` (Settings > Secrets and variables > Actions).
4. Pushed to `main`, which triggered the workflow automatically.
5. Opened the Actions tab to read the logs and confirm all steps passed.
6. Opened a pull request to confirm the `pull_request` trigger also runs the workflow.

## Evidence
See the `screenshots/` folder:
- successful workflow run with all steps green
- the secret step with the value masked
- the cache restored on a second run

## Troubleshooting
(Fill this in with real problems you hit and how you fixed them.)

- Problem:
  Fix:
