# USMLE Personal Command Center — Step 1

A burgundy-and-cream interactive single-page study dashboard.

## Included
- Ten-week daily curriculum (December 15, 2026 to February 21, 2027), with per-topic completion and rescheduling.
- UWorld daily study logs and progress; NBME and Free 120 score tracking.
- Focus timer, movement breaks, exam endurance tracker, wellness habits, achievements, and registration checklist.
- JSON backup export and restore; copyable daily reports.

## Using this dashboard
The site currently stores user-entered study data **only in the browser's localStorage**. It is **not** synced with GitHub, Airtable, Google Calendar or ChatGPT. It is not protected by an account login. Use the JSON backup feature regularly, particularly before switching devices or browsers. Changes to a published file do not automatically migrate locally saved records to other browsers.

## Publishing
GitHub Pages is available for public repositories on GitHub Free, and for private repositories on certain paid plans. Published Pages sites are generally public even when the repository is private. See [GitHub's official Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages).

If your plan supports Pages from this repository, navigate to **Settings → Pages → Build and deployment → Deploy from a branch → main → /(root)**, then save. You can access the site using the URL GitHub displays when deployment succeeds.

**Privacy:** Never commit personal medical records, UWorld screenshots or full copyrighted question PDFs, email addresses, credentials, backups, or private study entries to the repository. This repository contains application code and a general study syllabus, not your private logs. Even if source files are private, the website may be public.

## Development
- Edit `index.html` to change dashboard behavior or appearance.
- `README.md` documents the setup.
- GitHub revisions preserve history. No server-side persistence, Google Calendar sync or user authentication is configured yet.

The examination date shown is provisional and should be updated based on eligibility, accommodation decisions and assessment readiness.
