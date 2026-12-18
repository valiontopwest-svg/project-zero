# PROJECT ZERO

An offline-first, AI-assisted programming academy and desktop development environment built with Electron, React and TypeScript. It takes a complete beginner from "what is a variable" to building, debugging and running real projects in 29 languages.

## What is inside

- **Dashboard** — today's goal, streak, XP, next recommended lesson, quick-start actions.
- **AI Teacher** — chat tutor with Beginner / Intermediate / Advanced modes, lesson context, code attachments, streaming replies, Ollama / OpenAI-compatible / Anthropic providers, and an offline rule-based coach fallback.
- **Programming Academy** — 29 languages, 197 lessons, 7 tracks, 51 glossary terms. Every lesson has objectives, explanations, terminology, a code example, expected result, steps, common mistakes, a debug exercise, quiz, coding exercise, project and "Ask AI" prompts. Includes an interactive visual lab.
- **Live Coding Studio** — Monaco editor, multi-file projects, file explorer, xterm.js terminal, run/debug trace, HTML/CSS preview, search, Git panel, formatting, docs lookup and an AI assistant panel. Runs real code through locally installed toolchains.
- **AI Debugger** — paste an error or attach code/project, get the likely cause, line, explanation and a suggested fix. Code is never changed until you explicitly approve it. Works offline through a deterministic rule engine.
- **Project Builder** — a 13-step flow (idea → language → architecture → files → code → run → next steps) producing real starter projects from built-in recipes.
- **Free Toolbox** — a verified catalog of free and freemium developer tools, editors, engines, compilers and learning resources with licence and pricing notes, plus an environment setup assistant.
- **Local AI** — hardware detection, model fit guide, Ollama model pulls and provider setup.
- **Learning Progress** — XP, levels, streaks, activity heatmap, per-language completion, achievements and recent activity, computed from real tracked data.
- **Legal & Rules** — the Legal & Responsible Use Center: Terms of Service, Disclaimer, Acceptable Use Policy, Official User Rulebook, Educational Content Agreement, Privacy and Data Handling, and Third-Party Tools and Licensing. Includes a first-launch agreement gate, recorded acceptances with history, renewed acceptance when the agreement version changes, rulebook reminders on tool screens and a locally protected administrator console for editing documents, publishing versions and viewing agreement statistics.
- **Settings** — profile, teaching mode, sound, ambient effects, editor, AI, data and **application updates** (status, progress, restart-to-install).
- **Accounts & suspensions** - local account sign-up/sign-in gate (PBKDF2-SHA256 password hashes), signed-in account chip in the sidebar, Account card in Settings, and an owner moderation panel in the Legal & Rules administrator console that bans usernames or account IDs and publishes `banned.json` so every installed copy locks suspended accounts out of the entire app.
- **Automatic updates** — installed builds check for a newer version on launch and every 6 hours, download it in the background and install it on restart. A pill in the title bar announces available, downloading and ready-to-install updates.

## Legal & Responsible Use Center

- First launch shows the agreement gate with Terms of Service, Disclaimer, Acceptable Use Policy and the Official Rulebook. The acceptance checkbox is never pre-checked, Accept stays disabled until it is ticked, and closing the window does not count as acceptance.
- Declining keeps the user on the Legal Center and Settings while locking Dashboard, AI Teacher, Academy, Live Studio, AI Debugger, Project Builder, Free Toolbox, Local AI and Progress until the agreement is accepted.
- Acceptances are stored locally in the app state (`project-zero-state`) next to the signed-in account: agreement version, timestamp, effective date, accepted document identifiers and a local profile label. History is viewable in the Legal Center.
- Publishing a new agreement version marks earlier acceptances as outdated and requests renewed acceptance before restricted features reopen.
- Administrator controls are protected by a locally stored SHA-256 passcode hash. Unlocking lasts for the application session only. Admins can edit document text (originals are always restorable), change the title, publish a new version and effective date, review agreement statistics, and manage/publish the account suspension list.
- Tool screens (Studio, Debugger, Builder, Toolbox, Local AI) show a compact rulebook reminder that links to the Official Rulebook and can be hidden for the session.
- The policy documents are drafted by the project owner and have **not** been reviewed by legal counsel. Nothing in the app claims they are legally reviewed or legally enforceable.

## Accounts & suspensions

- Project Zero opens on an account gate: create a local account (username + password of 6+ characters) or sign in. Accounts exist only on the device (Zustand persist under `project-zero-accounts`); there is no account server, email or remote profile.
- Passwords are salted and hashed with PBKDF2-SHA256 (120,000 iterations) through WebCrypto; only salt + hash are stored. Sign out from the sidebar account chip or Settings -> Account.
- Suspension list: the public repo holds `banned.json` on `main` (usernames and/or account IDs, with optional reasons). Installed apps fetch it on launch and every 15 minutes through the main process; a matching signed-in account is locked out of the entire app (no Academy, Studio, AI, Builder, Toolbox or Local AI). A missing file is treated as an empty list. `PZ_BAN_LIST_URL` (http/https) overrides the feed for testing or a mirror.
- Owner moderation: Legal & Rules -> Administrator (passcode-gated) -> Account moderation & suspension list. Queue usernames/account IDs (or suspend a local account with one click), then enter a GitHub token with Contents: read/write on the repository and press Publish suspension list. The token stays in local storage on this device and is only used for the GitHub Contents API call from the main process. The app refuses to queue a suspension for the account currently signed in.
- Limits, stated plainly: accounts are device-local, so a determined person can create a different account with a new username; suspensions block the listed usernames and account IDs on every installation that syncs the list. A production-grade account system with server-verified identities would need a backend.
- Signing in is required before the Legal & Rules agreement gate appears; both gates apply (suspension lockout first, then agreement acceptance).

## Automatic updates

- Powered by `electron-updater` with the GitHub Releases provider (`valiontopwest-svg/project-zero`). Installed builds read `https://github.com/valiontopwest-svg/project-zero/releases/latest/download/latest.yml` on launch (after 4 s) and every 6 hours, download the new installer in the background and install it on quit or via **Restart & install update** (title-bar pill or Settings → About Project Zero → Application updates).
- Releasing an update: bump `version` in `package.json`, run `npm run dist`, then create a GitHub Release tagged `v<version>` (not a draft, not a prerelease) and attach the installer, `latest.yml` and the `.blockmap` from `release/`. Installed copies pick it up automatically.
- The feed can be overridden at runtime with the `PZ_UPDATE_URL` environment variable (http/https, generic provider layout with `latest.yml` at its root).
- A failed manual check shows the error and leaves the app usable; background check failures stay quiet. Development runs (`npm run dev` / `npm run start`) report “Installed builds only” and never contact the feed.
- Update manifests are unsigned unless you configure code signing; Windows SmartScreen shows the unknown-publisher prompt until the installer is signed.

## Tech stack

Electron 37, electron-vite, Vite 6, React 19, TypeScript 5.8, Zustand 5, Monaco Editor, xterm.js, react-markdown + remark-gfm, Prettier, diff, sql.js, Fontsource (Manrope, Instrument Serif, JetBrains Mono). Tests use Vitest; end-to-end checks use Playwright against the built Electron app.

## Commands

```bash
npm install          # install dependencies
npm run dev          # run in development with hot reload
npm run typecheck    # type-check main, preload and renderer
npm test             # run the Vitest suite (57 tests)
npm run build        # build main, preload and renderer into out/
npm run start        # preview the production build in Electron
npm run package      # build an unpacked Windows app in dist/
npm run dist         # build a Windows installer in release/
```

## Project layout

```
project-zero/
├─ src/
│  ├─ main/                 Electron main process: windows, IPC, runner, terminal, AI, toolchains, files
│  ├─ preload/              Context-isolated bridge exposed as window.pz
│  ├─ shared/               Shared TypeScript contracts, types and toolchain metadata
│  └─ renderer/src/
│     ├─ components/        Layout (title bar, sidebar, agreement gate, rule reminder) and UI primitives
│     ├─ data/              Curriculum, tool catalog, models, docs, recipes, achievements, legal documents
│     ├─ features/          One folder per section (dashboard, teacher, academy, studio, debugger, builder, toolbox, localai, progress, legal, settings)
│     ├─ lib/               AI client/prompts/offline coach, debug analyzer, legal helpers, progress math, formatting, scratch interpreter, monaco/prettier setup
│     ├─ store/             Persisted app store (Zustand + localStorage) and transient UI store
│     └─ styles/            Design tokens and per-area CSS
├─ scripts/                 Curriculum build pipeline and seed data
├─ tests/                   Vitest unit tests
└─ out/                     Build output (generated)
```

## Notes

- Code runs only with toolchains installed on your own machine. The Environment Setup assistant detects what is present and can install missing toolchains with your approval.
- AI requests go only to the provider you configure. Ollama stays local. API keys are kept in local app storage and sent only to the selected provider.
- Course snippets are executed in temporary sandboxes under the OS temp directory and cleaned up afterwards.
- Curriculum data is generated: edit `scripts/seed-data.json` and run `node scripts/build-curricula.mjs` to regenerate `src/renderer/src/data/curriculum/*.json`.