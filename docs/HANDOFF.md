# Project handoff (read this first in a new session)

A new session starts in a fresh container and may land on the wrong branch, so the state of the project lives here and in `CLAUDE.md`, not in anyone's memory.

## App id
The Android package name is `com.al.geodegenesis` (fixed by the Play Console app, it cannot be changed later). It is set in `capacitor.config.ts`, `android/app/build.gradle` and `android/app/src/main/java/com/al/geodegenesis/MainActivity.java`, and as `PACKAGE_NAME` in `.github/workflows/android-release.yml`.

## Branches
- **`testing`** is the working branch. It has all current work. Start every session with `git fetch origin testing && git checkout -B testing origin/testing`.
- `claude/modest-johnson-0gdtv3` is the original session branch and is old (it stops at Stage 6).
- `main` gets merges from `testing` when you decide a build is good.
- Work that is not pushed to GitHub is lost when a session's container is reclaimed. Push after every change.

## What the game is now
A pure gacha (no idle or tap income). Tabs: Daily, Pulls (home), Vault (+ Shop), Crew. See `README.md` and the "Game rules" section of `CLAUDE.md`. Highlights:
- Gold gem machine drawn in code, free first pull, progressive tab unlocks.
- Free pull on a 4-hour wait, shortened by crew gems (passive), a rewarded ad, or shards.
- Login calendar, daily and weekly goals, collection rewards, set bonuses, spark and shard exchange.
- Gem preview card with exact stats and crew totals before and after.
- Ads: Google AdMob test ads in the Android app only. The browser has no ads and shows no ad UI.
- Save format is v5 with migrations. Cloud save (Firebase) and Remote Config are built but need a real Firebase project (`docs/firebase-setup.md`).

## Verified vs not verified
- Verified: 331 unit tests, web build, and real-browser play-throughs of every screen.
- **Never run:** the Android build (no Android SDK in the authoring environment), AdMob ads, Firebase, and the CI publishing workflow. Treat `docs/release/release-checklist.md` section 7 as required.

## Publishing
Rule: before merging to `main`, show the current version and ask the owner which version they want and approve the release notes in `distribution/whatsnew/whatsnew-en-US` (see `CLAUDE.md`). Use `[skip ci]` in docs-only commit messages.
Pushes to `testing` build a signed bundle and upload it to the Play Closed testing track (`.github/workflows/android-release.yml`, secrets and setup in `docs/release/ci-publishing.md`).

## Still to do, in order
1. Follow `docs/release/ci-publishing.md` (Play Console app, keystore, service account, GitHub secrets).
2. Replace Google's test AdMob ids with real ones (`release-checklist.md` section 3).
3. Fill in the privacy policy placeholders and host it.
4. Device test pass, then promote from internal testing.

## Useful commands
```bash
npm ci
npm test -- --watch=false     # unit tests
npm run build                 # web build
npm run sim                   # economy simulation
npm run assets                # regenerate icons and store art (needs Playwright)
npm run android:debug         # needs the Android SDK
```
Node 22.22.3+ or 24 is required.

## Web preview
`netlify.toml` builds the web version. Connect the repo in Netlify once to get a hosted preview of `testing` that survives any session reset.
