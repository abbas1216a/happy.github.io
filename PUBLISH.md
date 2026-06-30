# Publish `happy-birthday` to GitHub Pages

This repository includes a GitHub Actions workflow that automatically deploys the `happy-birthday` folder to the `gh-pages` branch when you push to `main` or `master`.

Expected URL after a successful deploy:

```
https://<YOUR_GITHUB_USERNAME>.github.io/<YOUR_REPO_NAME>/
```

Notes and steps:

1. Make sure the repository is pushed to GitHub and your default branch is named `main` or `master`.
2. If your repository is private, either make it public or enable GitHub Pages for private repos (may require a paid plan).
3. Push your latest commits now — the workflow will run and publish the `happy-birthday` folder as a site on the `gh-pages` branch.

To push from your local repo (example):

```bash
git add .
git commit -m "Add GitHub Pages deploy workflow"
git push origin main
```

4. After the workflow completes (check the Actions tab), visit:

```
https://<YOUR_GITHUB_USERNAME>.github.io/<YOUR_REPO_NAME>/
```

If you'd like the site to live under a subpath `happy-birthday/`, the action already deploys the folder itself, so the root URL above will show the folder index.

Troubleshooting:
- If the Action fails, open the Actions tab and inspect the `Deploy \'happy-birthday\' to GitHub Pages` job logs.
- Ensure `GITHUB_TOKEN` has permissions (default token works for this action).

Want me to also prepare a Netlify/Vercel deploy config instead? (they give an immediate URL on deploy)