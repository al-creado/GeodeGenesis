# Publishing to Google Play from GitHub

Two workflows live in `.github/workflows/`:

| File | When it runs | What it does |
|---|---|---|
| `ci.yml` | every push and pull request (except `testing` and `v*` tags) | tests + web build |
| `android-release.yml` | push to `testing`, or a tag like `v1.0.1` | tests, then publishes (see below) |

- **Push to `testing`** builds a signed `.aab` and uploads it to the Play **Closed testing** track (called `alpha`, the default closed track). To use another track, add a repository variable `PLAY_TRACK` (Settings > Secrets and variables > Actions > Variables), for example `internal` or the name of a custom closed track. Release notes come from `distribution/whatsnew/whatsnew-en-US`.
- **Push a tag `v*`** (for example `git tag v1.0.1 && git push origin v1.0.1`) builds and uploads to **production** as a **10% staged rollout**, but only after someone approves the `production` environment. It refuses to run if Google's test ad ids are still in the config.
- Until the secrets below exist, both only run the tests and print a notice. Nothing is published.
- Play still reviews production releases, so a tag does not go live instantly.

## Get your first signed bundle (needs only the 4 signing secrets)
Do steps 2 and 4 below with the four `ANDROID_*` secrets only. Then open the repo's **Actions** tab, choose **Build signed AAB**, click **Run workflow**, and download the `geode-genesis-release-aab` artifact when it finishes (it is kept for 14 days). Upload that `app-release.aab` to Play Console by hand. The `PLAY_SERVICE_ACCOUNT_JSON` secret is only needed later, for automatic uploads.

The bundle still contains Google's test ads. That is fine for Internal testing, but do not promote it to production.

## One-time setup (in this order)

### 1. Create the app in Play Console and publish the first build by hand
Google's API cannot create an app or its first release.
1. Create the developer account and the app (see `release-checklist.md` sections 1 and 5).
2. Complete the listing, privacy policy, Data safety, content rating and target audience.
3. Build the first bundle yourself (`release-checklist.md` section 4) and upload it to **Internal testing**.
4. Turn on **Play App Signing** (the default for new apps).

### 2. Create the upload keystore
```bash
keytool -genkeypair -v -storetype PKCS12 -keystore geode-genesis-upload.jks \
  -alias upload -keyalg RSA -keysize 2048 -validity 10000
base64 -w0 geode-genesis-upload.jks > geode-genesis-upload.jks.b64    # macOS: base64 -i file -o file.b64
```
Keep the `.jks` and its passwords backed up somewhere private. Never commit them.

### 3. Create a Google Play service account
1. Google Cloud Console: create a project (or use the Firebase one) and enable the **Google Play Android Developer API**.
2. IAM and Admin > Service accounts: create one, then create a **JSON key** for it.
3. Play Console > Users and permissions > Invite new users: paste the service account email and give it access to **this app** with permission to **release to production** and **release apps to testing tracks**.
4. It can take a few hours before the permission works.

### 4. Add GitHub secrets
Repository Settings > Secrets and variables > Actions > New repository secret:

| Secret | Value |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | contents of `geode-genesis-upload.jks.b64` |
| `ANDROID_KEYSTORE_PASSWORD` | keystore password |
| `ANDROID_KEY_ALIAS` | `upload` |
| `ANDROID_KEY_PASSWORD` | key password |
| `PLAY_SERVICE_ACCOUNT_JSON` | the whole service-account JSON file contents |

### 5. Protect production
- Settings > Environments > New environment `production` > **Required reviewers**: add yourself. This is the approval gate for tags.
- Settings > Branches: add a protection rule for `main`, and under Rulesets restrict who can create `v*` tags, so only you can ship.

### 6. Switch to real ads before the first production tag
`release-checklist.md` section 3: real AdMob app id and rewarded unit id, `useTestAds: false`. The workflow blocks a production release until this is done.

### 7. Try it
Push to `testing`. In the Actions tab, the `Android release` run should go green and a new build should appear under Play Console > Testing > Closed testing within a few minutes (testers still get it after Google's review of that track).

## Closed testing specifics
- **Create the track first:** in Play Console > Testing > Closed testing, create the track (the default one is named "Alpha"), add a testers email list, and publish a first release by hand with the `.aab` from the "Build signed AAB" workflow. Google's API only works on an app that already has a release.
- **Custom track name:** if you made your own closed track, set `PLAY_TRACK` to its exact name.
- **Draft app error:** if the run fails with "Only releases with status draft may be created on a draft app", set the variable `PLAY_RELEASE_STATUS` to `draft`, then open the draft in Play Console and click Roll out.
- **Testers:** testers get the build after Google's review of the track update, which can take hours to days the first time.

## Troubleshooting
- **"Version code has already been used":** raise `VERSION_CODE_OFFSET` in `android-release.yml` above your highest uploaded code. Codes are `run number + offset`.
- **403 from Google Play:** the service account lacks permission on the app yet, or the API is not enabled.
- **"Only releases with status draft may be created on a draft app":** the app has no published release yet. Finish step 1 first.
- **Signing errors:** check the alias and both passwords, and use the keystore registered as the upload key. If you lose it, Play Console can reset the upload key.
- This workflow has not been run yet (it needs your secrets and a first manual release), so expect to adjust it on the first try.
