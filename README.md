# NativeFlow Workflows

Reusable GitHub Actions workflows that build and release [NativeFlow](https://nativeflow.app) apps. [appitool](https://appitool.appibara.com) does the signing, building and uploading.

| Workflow | What it does |
|---|---|
| [`release.yml`](.github/workflows/release.yml) | Builds, signs and uploads the iOS and Android apps |
| [`bundle-js.yml`](.github/workflows/bundle-js.yml) | Creates the JS bundle zip for each platform |

## Release an app

```yaml
# .github/workflows/release.yml in the app's repo
name: Release

on:
  workflow_dispatch:
    inputs:
      platform:
        type: choice
        options: [both, ios, android]
        default: both
      distribution:
        type: choice
        options: [appstore, adhoc]
        default: appstore

permissions:
  contents: write # appitool pushes the release tag

jobs:
  release:
    uses: appibara-ltd/nf-workflows/.github/workflows/release.yml@v2
    with:
      platform: ${{ inputs.platform }}
      distribution: ${{ inputs.distribution }}
    secrets: inherit
```

- `appstore` uploads to TestFlight and Google Play.
- `adhoc` uploads to Firebase App Distribution.
- `secrets: inherit` only works for repos in the same organization or enterprise. Elsewhere, pass each secret by name.

### Two kinds of repo

- **Full project** (has `ios/`, `android/` and `package.json`): leave `sdk-version` empty.
- **`nf_files` only**: set `sdk-version`. The workflow downloads `https://sdk.nativeflow.app/sdk/base-<version>.zip` and lays it under the repo. Files already in the repo win over the SDK's. Also set `name`, `version`, `bundle-id` and `owner`, or the app keeps the SDK's defaults.

If `src/nf_files` exists, the workflow runs `npm run app splash` and `npm run app compile` before building.

### Inputs

| Input | Default | Description |
|---|---|---|
| `platform` | `both` | `both`, `ios` or `android` |
| `distribution` | `appstore` | `appstore` or `adhoc` |
| `dry-run` | `false` | Run appitool without changing the project or uploading |
| `name`, `version`, `bundle-id`, `owner` | project's value | Applied with `npm run app set` |
| `build-number` | store's latest + 1 | Build number / version code |
| `sdk-version` | | NativeFlow SDK version, for `nf_files` repos |
| `sdk-url` | `https://sdk.nativeflow.app/sdk` | Where the SDK is downloaded from |
| `prebuilds` | `true` | Download the SDK's compiled native libraries. `false` doesn't turn off rnrepo, see [Prebuilds](#prebuilds) |
| `disable-rnrepo` | `false` | Turn off the rnrepo plugin and compile all native libraries from source |
| `prebuilds-url` | `https://sdk.nativeflow.app/prebuilds` | Where the prebuilds are downloaded from |
| `appitool-version` | `latest` | Pin it for repeatable builds |
| `node-version` | project's, then `24` | |
| `bun-version` | project's, then `latest` | Only used with a `bun.lock` |
| `java-version` | project's, then `zulu-17` | |
| `xcode-version` | `27.2` | Version or range, such as `^27`. The NativeFlow prebuilds are built with 27.2 |
| `use-frameworks` | `dynamic` | `static`, `dynamic` or empty. React Native Firebase with Swift packages rejects `static` |
| `ios-runner` | `xcode-27` | Must have the chosen Xcode. `macos-26` only has Xcode 26 |
| `android-runner` | `ubuntu-latest` | |
| `artifact-retention-days` | `7` | How long the IPA, AAB or APK stays on the run |

### Prebuilds

With `sdk-version` set, `release.yml` downloads the SDK's compiled native libraries from `prebuilds-url` to `prebuilds/ios` and `prebuilds/android` in the app. The build then takes them from there instead of compiling them.

- Each library has its own file, such as `prebuild-ios-react-native-screens-4.31.0-rn0.88.1-<fingerprint>.zip`. The SDK's `prebuilds.json` has the names. SDK versions with the same library share its file, so never delete one that another SDK names.
- SDKs up to `0.0.22-rc.50` have no `prebuilds.json`. All their libraries are in `prebuilds-ios-<version>.zip` and `prebuilds-android-<version>.zip`.
- SDKs before `0.0.22-rc.46` don't use prebuilds.
- If a library can't be downloaded, the run shows a warning and compiles that one from source.
- On iOS they need Xcode 27.2 and `use-frameworks: dynamic`, the defaults. If you change either, set `disable-rnrepo: true`.
- `prebuilds: false` only skips this download. The app's rnrepo plugin stays on and can take libraries from rnrepo.org, which don't have the SDK's patches. To compile everything from source, set `disable-rnrepo: true`. It also works in full projects that use rnrepo.
- JS bundles don't need them.

### Build files

The IPA, AAB or APK is attached to the run as `<bundle-id>_<platform>_<distribution>`, such as `com.example.app_ios_appstore`.

### Tools

[mise](https://mise.jdx.dev) installs Node.js, Bun, Java and ccache. Pin versions in the project's `.tool-versions` or `mise.toml`; the inputs override them. The SDK brings its own `.tool-versions`. CocoaPods and Xcode come from the runner.

### Secrets

| Secret | Needed for |
|---|---|
| `APPLE_KEY`, `APPLE_KEY_ID`, `APPLE_ISSUER_ID` | iOS. The key is Base64 or raw PEM |
| `MATCH_GIT_URL`, `MATCH_GIT_TOKEN`, `MATCH_PASSWORD` | Signing on both platforms: Apple certificates and profiles, and the Android keystore with its passwords. The token is an HTTPS token or an SSH private key |
| `GOOGLE_KEY` | Google Play and Firebase. Service account JSON, raw or Base64 |
| `FIREBASE_IOS_APP_ID`, `FIREBASE_ANDROID_APP_ID` | `adhoc` |
| `APPLE_TEAM_ID`, `MATCH_GIT_BRANCH` | Optional. The branch defaults to `master` |
| `SLACK_URL`, or `SLACK_BOT_TOKEN` and `SLACK_CHANNEL` | Optional Slack messages |
| `KOKONO_URL`, `KOKONO_E2E_PUBLIC_KEY` | Optional KokoNo notifications |

CI only reads the signing repo. Create certificates, profiles and keystores beforehand on your computer with [`appitool match`](https://appitool.appibara.com/commands/match).

## Create JS bundles

```yaml
jobs:
  bundle:
    uses: appibara-ltd/nf-workflows/.github/workflows/bundle-js.yml@v2
    with:
      sdk-version: 0.0.22-rc.44
      name: My App
      version: 1.0.0
      bundle-id: com.example.app
      owner: Example Ltd
```

Each platform's zip is attached to the run as `<bundle-id>_<platform>`. The inputs work as in `release.yml`; `runner` picks the machine.

## Release from your computer

```sh
appitool flow ios -d adhoc
appitool flow android -d appstore --dry-run
```

appitool reads the names in the secrets table from the environment or `.env`.

## Working on this repo

`release.yml` and `bundle-js.yml` load the actions in `.github/actions` from the `v2` branch, so changes there take effect for every app once they are pushed to `v2`.
