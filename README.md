# RGenerator

Desktop app that writes a tailored resume for every job you apply to. Paste a
job-post link: RGenerator reads the posting, writes the resume with your own
ChatGPT account, saves it as a PDF, and keeps a record of the application.

**Stack:** Electron · Next.js (static export) · SQLite via `sql.js` (no native build needed).
**Current version:** 3.1.13 (Windows).

## What's in the app

The left sidebar has seven sections. Collapse it with the `‹` button to a narrow
rail of letters (**Ab Ap S P Ac G B**, full name on hover); it collapses on its
own when the window is narrower than 1200px.

| Section | What it does |
| --- | --- |
| **About** | What the app does, the running version and data profile. The app opens here. |
| **Applications** | Every generated resume, searchable and filterable by day — across all accounts or per account. Export CSV, Export SQLite, Import SQLite. |
| **Settings** | API keys, proxies, download folder, database sharing and backup, light/dark theme, license. |
| **Prompts** | The prompts sent to ChatGPT; add, edit and pick the active one. |
| **Accounts** | The people you write resumes for: personal info plus any number of work-history entries. |
| **Generate** | The main workflow (below). |
| **Build** | Paste a resume JSON reply from ChatGPT, pick an account and a style, preview the PDF pages and save. Nothing is extracted or added to Applications. |

### Generate

1. Paste job-post links into the **Jobs** column — one per line, or a column
   copied from Google Sheets — and press **Start**. Each link opens its own job tab.
2. Each job extracts the role, company and full description from the post,
   then writes the resume in the embedded ChatGPT tab and saves a PDF to your
   download folder.
3. Up to **20 jobs run at once**; links beyond the free threads stay in the box
   for the next Start. Finished jobs have buttons to copy the PDF's location
   and open the resume; any job with a link can open its job post.

**Job 0** is the template every new job copies its account and Additional Info
from; it is never closed. **Clear** closes every job that isn't running.

Resumes use one of 20+ templates with your own name/content colours, font and
size (the **Resume Styles** panel, shared with Build).

**Duplicates:** copying a resume's location warns you if the same account has
already applied to the same company and role, with the date of the first one.

**Connection:** each run goes out over your own IP or a proxy from
Settings → Proxy — chosen in Generate, and used for both the ChatGPT tab and
the API calls.

### API keys

Settings → API holds keys for **Google Gemini**, **OpenAI** and **Anthropic**,
each with a chosen model. Gemini keys read job posts and refine the ChatGPT
prompt; Gemini or Anthropic keys import resume PDFs.

### License

Each copy is activated with a license key tied to the machine's Machine ID
(shown on the activation screen and in Settings → Security).

## Development

Requires Node.js and npm.

```bash
npm ci
npm run dev          # Next dev server + Electron with hot reload
npm run start        # production-like: builds the Next.js export, then launches Electron
```

> If `npm ci` warns that `electron`'s install script isn't covered by
> `allowScripts`, the Electron binary wasn't downloaded and `npm run dev` won't
> start. Run `npm install-scripts approve electron`, then `npm ci` again.
> Packaging (below) is not affected — electron-builder fetches its own copy.

## Packaging (Windows)

```bash
npm run dist                          # installer -> release/RGenerator Setup <version>.exe

npm run build:next                    # single portable exe -> release/RGenerator <version>.exe
npx electron-builder --win portable
```

- **Close any copy of the exe that is running from `release/` first.** Windows
  locks the file, and the build hangs at the last step trying to overwrite it.
  Alternatively, build into another folder:
  `npx electron-builder --win portable -c.directories.output=release-single`.
- The exe is not code-signed, so Windows SmartScreen may warn on first run.
- `build/afterPack.js` stamps the app icon onto the exe (`rcedit`, with a
  PowerShell fallback); it never fails the build.

## Project layout

```
electron/   main process: window, IPC, database (db.js), AI calls (ai.js), licensing
renderer/   Next.js UI: pages/index.jsx (shell + sidebar), components/, lib/, styles/
build/      packaging helpers: icon, afterPack.js, profile-shortcut script
```

## Data location

Each copy keeps its data in Electron's `userData` folder (Windows:
`%APPDATA%\RGenerator`): the SQLite database `rgenerator.sqlite`, the
signed-in ChatGPT session and `local-prefs.json`. Data from the previous
`Careerva` and `TailorApply` names is migrated on first launch.

Back up the whole database or import selected items (API keys, accounts,
prompts, proxies, settings) from another `.sqlite` file in Settings → Database.

## Running several copies at once

Each simultaneous copy needs its own **profile**: its own ChatGPT session and
settings. Two processes cannot share a profile — a Chromium profile directory
takes process-wide locks, so the second copy loses the ChatGPT login.

```powershell
RGenerator.exe --profile=P1        # %APPDATA%\RGenerator Profiles\P1
RGenerator.exe --profile=P2        # …\P2
.\build\create-profile-shortcuts.ps1   # desktop shortcuts for P1, P2, P3
```

`RGENERATOR_PROFILE` does the same thing. The unpacked build and the portable
exe take a data folder of their own automatically, so either can run beside an
install without a flag. Launching a profile that is already running brings its
window forward. A named profile shows in the window title and at the top of the
sidebar (as initials when it's collapsed).

**Sharing data between copies.** By default each profile has its own database.
To have several copies use the same accounts, keys, prompts and application
history, point them at one folder in Settings → Database. The shared database
is two files there — `settings.sqlite` and `history.sqlite` — and every change
is saved under a lock file, so copies don't overwrite each other. The ChatGPT
login and per-app settings stay in each copy's own folder. Without sharing,
merge histories with **Export SQLite** / **Import SQLite** in Applications.

Per profile you need a ChatGPT sign-in and, unless the database is shared, an
API key in Settings. Prefer a separate ChatGPT account and Gemini key per
profile if you run several generations in parallel, or they compete for the
same rate limits.

The system clipboard is one slot shared by the whole desktop, so under a profile
the app never writes the prompt there on its own — copies running side by side
would overwrite each other's. The prompt is typed into ChatGPT directly, and the
reply is read back from ChatGPT's own API, so no part of a run depends on the
clipboard. Use **Copy prompt** in the ChatGPT tab when you want one on the
clipboard by hand.
