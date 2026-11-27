`---
name: deploy
description: Deploy the app to staging — runs all tests, builds the production bundle, then pushes to the staging environment. Use when the user says "deploy", "ship", "push to staging", or wants to release the app.
user-invocable: true
allowed-tools:
  - Bash
---

# /deploy — Deploy to Staging

Deploy the finance tracker app to the staging environment by running through three sequential stages. Stop and report immediately if any stage fails — never skip ahead.

Arguments passed: `$ARGUMENTS`

---

## Stages

### 1. Run tests

Run the full test suite:

```bash
npm test -- --run
```

- If the project has no test suite configured (exit code 0 with "no tests found" output is acceptable), note it and continue.
- If any tests **fail**, stop. Report which tests failed and do not proceed to build or deploy.

### 2. Build production bundle

```bash
npm run build
```

- If the build fails (non-zero exit), stop. Show the error output and do not proceed to deploy.
- On success, report the output directory (usually `dist/`) and bundle size summary from the build output.

### 3. Push to staging

```bash
npm run deploy:staging
```

If that script does not exist in `package.json`, fall back to:

```bash
npx vite preview --host
```

and inform the user that no `deploy:staging` script was found, and they should configure one (e.g. with `rsync`, `gh-pages`, Netlify CLI, Vercel CLI, etc.).

---

## Output

After all stages complete, print a short summary:

```
✓ Tests     — passed (or skipped: no test suite configured)
✓ Build     — dist/ generated, <size>
✓ Staging   — deployed to <url or note>
```

If any stage fails, print:

```
✗ <Stage> failed — deployment aborted
```

and show the relevant error.
