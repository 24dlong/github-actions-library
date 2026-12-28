# GitHub Actions Library

A collection of reusable GitHub Actions for various technologies, designed for reusability.

Contributing a workflow, action, input or check? Read [ARCHITECTURE.md](ARCHITECTURE.md)
first. It explains the hub-and-spoke design, when to use an action vs a reusable workflow,
naming conventions, and why check names are a contract with branch protection.

## Migrating from v6 to v7

v7 turns each standard pipeline into a reusable workflow, so a repository keeps only its
triggers, permissions and repository-specific inputs. Adding a check or swapping a
technology becomes a change in this repository only.

- **Workflows and actions were renamed or removed.** Update the `uses:` path in your
  caller workflow. Inputs, secrets and behavior are unchanged, except for the check names
  below.

  | v6 | v7 |
  | --- | --- |
  | `.github/workflows/terraform-deploy.yml` | `.github/workflows/deploy.yml` |
  | `.github/workflows/terraform-destroy.yml` | `.github/workflows/destroy.yml` |
  | `.github/workflows/nextjs-publish.yml` | `.github/workflows/javascript-application-publish.yml` |
  | `.github/workflows/nextjs-pull-request.yml` | `.github/workflows/javascript-pull-request.yml` (same `expo-working-directory` input) |
  | `actions/nextjs/publish` | `actions/application/publish` |
  | `actions/nextjs/quality-gate` | `actions/javascript/quality-gate` |

- **Check names changed.** The reusable pull request workflows name their jobs `Core`,
  `Expo` and `Visual Tests`. Set `name: Quality Gate` on the caller job so every stack
  reports the same checks, and update branch protection or rulesets:

  | v6 check | v7 check |
  | --- | --- |
  | `Quality Gate \| Core` | `Quality Gate / Core` |
  | `Quality Gate \| Expo` | `Quality Gate / Expo` |
  | `Quality Gate \| Visual Tests` | `Quality Gate / Visual Tests` |
  | `quality-gate / Quality Gate \| Core` (from `nextjs-pull-request.yml`) | `Quality Gate / Core` |
  | `quality-gate / Quality Gate \| Expo` (from `nextjs-pull-request.yml`) | `Quality Gate / Expo` |

  A caller whose job is not named `Quality Gate` reports a different check and stays
  blocked on the required one, so rename the job in the same change that updates the
  ruleset.
- **New reusable workflows** replace per-repository job definitions. The composite
  actions are unchanged and remain available.

  | If your workflow runs | Use instead |
  | --- | --- |
  | `actions/quality-gate` | `pull-request.yml` |
  | `actions/publish` | `publish.yml` |
  | `actions/publish`, then `actions/terraform/deployment-pr` | `release.yml` |
  | `actions/javascript/quality-gate` (plus `expo/quality-gate`, `visual-tests`) | `javascript-pull-request.yml` |
  | `actions/javascript/publish` or `library/publish` (plus `visual-tests`) | `javascript-publish.yml` |

  `actions/javascript/library/publish` is a thin wrapper around `publish`, so
  `javascript-publish.yml` covers both. In `javascript-publish.yml`, `Visual Tests` gates
  the release; callers that ran `visual-tests` in parallel with `publish` now get a
  release that waits for it.
- `javascript-application-publish.yml` (was `nextjs-publish.yml`) now runs its release
  through `javascript-publish.yml`. Only the `uses:` path changes for callers.

## Required status checks

A job that runs through a reusable workflow is reported as
`<caller job name> / <job name in the reusable workflow>`. The workflow name and the
event shown in the GitHub UI are not part of the check name. Every pull request workflow
here names its jobs `Core`, `Expo` and `Visual Tests`, and callers name their job
`Quality Gate`, so the required checks are the same for every stack:

| Check | Reported when |
| --- | --- |
| `Quality Gate / Core` | always (every pull request workflow, `python-pull-request.yml` included) |
| `Quality Gate / Expo` | `javascript-pull-request.yml` with `expo-working-directory` set |
| `Quality Gate / Visual Tests` | `javascript-pull-request.yml` with `visual-tests: true` |
| `Quality Gate / Container E2E` | `pull-request.yml` or `javascript-pull-request.yml` with `container-e2e: true` |

```yaml
jobs:
  quality-gate:
    name: Quality Gate # required: it is part of the check name
    permissions:
      contents: read
    uses: 24dlong/github-actions-library/.github/workflows/pull-request.yml@v7
```

Require `Quality Gate / Core` everywhere, and add `Expo` and `Visual Tests` for
repositories that run them.

## Migrating from v5 to v6

- **All action inputs are kebab-case.** AWS inputs are prefixed with the service they
  configure, because CodeArtifact and ECR can live in different AWS accounts:

  | v5 input | v6 input |
  | --- | --- |
  | `AWS_ACCOUNT_ID` | `codeartifact-aws-account-id` |
  | `AWS_REGION` | `codeartifact-aws-region` |
  | `AWS_ROLE_TO_ASSUME` | `codeartifact-aws-role-to-assume` |
  | `AWS_CODE_ARTIFACT_DOMAIN` | `codeartifact-domain` |
  | `AWS_CODE_ARTIFACT_REPOSITORY` | `codeartifact-repository` |
  | `REGISTRY_NAMESPACE` | `codeartifact-registry-namespace` |
  | `GITHUB_TOKEN` (javascript/publish, library/publish, commit) | `github-token` |
  | `GITHUB_APP_CLIENT_ID`, `GITHUB_APP_PRIVATE_KEY`, `GITHUB_APP_SLUG` | `github-app-client-id`, `github-app-private-key`, `github-app-slug` |
  | `GITHUB_WORKFLOWS_CLIENT_ID`, `GITHUB_WORKFLOWS_PRIVATE_KEY` (publish) | `github-app-client-id`, `github-app-private-key` |
  | `CHROMATIC_PROJECT_TOKEN` | `chromatic-project-token` |
  | `STORYBOOK_TARGET`, `AUTOMATION_BRANCH`, `BASE_BRANCH` | `storybook-target`, `automation-branch`, `base-branch` |
  | `BRANCH`, `COMMIT_MESSAGE` (commit) | `branch`, `commit-message` |
  | `aws-role-to-assume`, `aws-region` (docker/publish) | `ecr-aws-role-to-assume`, `ecr-aws-region` (optional, defaults to the region in `ecr-repository-uri`) |

  Environment variables exported to `make` (`AWS_ACCOUNT_ID`, `AWS_CODE_ARTIFACT_*`,
  `REGISTRY_NAMESPACE`, `GITHUB_TOKEN`) keep their names.
- `actions/javascript/expo/quality-gate` no longer runs the base JavaScript Quality Gate.
  Run `actions/javascript/quality-gate` and `actions/javascript/expo/quality-gate` as
  separate jobs. Use `working-directory` when the Expo app isn't at the repository root.
- `actions/terraform/tfvars-bump-pr` now defaults `variable` to `image_tag` (was
  `image_uri`).
- The JavaScript setup actions now export `CODEARTIFACT_AUTH_TOKEN`, `AWS_ACCOUNT_ID`,
  `AWS_CODE_ARTIFACT_DOMAIN`, `AWS_CODE_ARTIFACT_REPOSITORY` and `REGISTRY_NAMESPACE` to
  the job environment. Registry auth scripts that already call `aws codeartifact login`
  keep working.
- New: `actions/aws/codeartifact-token`, `actions/nextjs/*`, and the
  `nextjs-pull-request.yml` / `nextjs-publish.yml` reusable workflows.
  `actions/docker/publish` gains optional CodeArtifact inputs and an `image-tag` output.
  `actions/javascript/publish` gains `released` and `version` outputs.

## Usage

### Actions for Javascript Repositories
#### Quality Gate
Ensures code quality by running lint, test, and build steps. Can be run in a variety of
contexts, but most commonly on pull_request and on merge

Requires a Makefile with the following commands implemented:

- `make setup-env`: Used to install or setup any software required before installing dependencies, like corepack
- `make install`: Installs dependencies.
- `make lint`: Runs linting checks.
- `make test`: Executes tests, preferable a coverage check
- `make build`: Builds the project.

```yaml
uses: 24dlong/github-actions-library/actions/javascript/quality-gate@v7
with:
  codeartifact-aws-account-id: ${{ vars.AWS_CODE_ARTIFACT_ACCOUNT_ID }}
  codeartifact-aws-region: ${{ vars.AWS_REGION }}
  codeartifact-aws-role-to-assume: ${{ vars.AWS_ROLE_TO_ASSUME }}
  codeartifact-domain: ${{ vars.AWS_CODE_ARTIFACT_DOMAIN }}
  codeartifact-repository: ${{ vars.AWS_CODE_ARTIFACT_REPOSITORY }}
  codeartifact-registry-namespace: ${{ vars.REGISTRY_NAMESPACE }}
```

Every JavaScript action takes these six `codeartifact-*` inputs; they are omitted from
the examples below.

#### Expo Quality Gate
Runs Expo-specific checks (currently Expo Doctor) for the Expo project in
`working-directory`. It checks out and installs dependencies itself and does **not** run
the base Quality Gate, so run it as a separate job next to it.

Requires `make setup-env` and `make install`.

```yaml
uses: 24dlong/github-actions-library/actions/javascript/expo/quality-gate@v7
with:
  working-directory: apps/mobile # optional, default .
```

### Publish
Executes the quality gate action and executes a publish command if checks pass.
```yaml
uses: 24dlong/github-actions-library/actions/javascript/publish@v7
with:
  github-token: ${{ secrets.GITHUB_TOKEN }}
```

In addition to the Makefile requirements for the Quality Gate action, a `make publish`
command must also be implemented. This command should use the tool of your choice to
create a GitHub release and a `v<semver>` tag (e.g. semantic-release).

Outputs `released` (`'true'` when `make publish` created a new `v*` tag on `HEAD`) and
`version` (that tag without the leading `v`). Check out with `fetch-depth: 0` first.

### Library Publish
Runs quality checks and publishes a JavaScript library to AWS CodeArtifact. A thin wrapper
around Publish with the same inputs and outputs.
```yaml
uses: 24dlong/github-actions-library/actions/javascript/library/publish@v7
with:
  github-token: ${{ secrets.GITHUB_TOKEN }}
```

In addition to the Makefile requirements for the Quality Gate action, a `make publish`
command must also be implemented. In the case of the `library/publish` action, this
command should also publish the library to CodeArtifact. The action handles authentication.

### JavaScript Reusable Workflows
Callers keep their triggers, permissions and inputs; the jobs live here. Both workflows
read the six CodeArtifact repository variables (`AWS_CODE_ARTIFACT_ACCOUNT_ID`,
`AWS_REGION`, `AWS_ROLE_TO_ASSUME`, `AWS_CODE_ARTIFACT_DOMAIN`,
`AWS_CODE_ARTIFACT_REPOSITORY`, `REGISTRY_NAMESPACE`) from the calling repository.

#### JavaScript Pull Request
Runs `Core` (the JavaScript Quality Gate), plus `Expo` when `expo-working-directory` is
set, `Visual Tests` when `visual-tests` is true and `Container E2E` when
`container-e2e` is true. Name the caller job
`Quality Gate` (see Required status checks).

```yaml
# .github/workflows/pull-request.yml
on:
  pull_request:
    branches: [main]

jobs:
  quality-gate:
    name: Quality Gate
    permissions:
      id-token: write
      contents: read
    uses: 24dlong/github-actions-library/.github/workflows/javascript-pull-request.yml@v7
    with:
      expo-working-directory: apps/mobile # optional, runs Quality Gate / Expo
      visual-tests: true # optional, runs Quality Gate / Visual Tests
      container-e2e: true # optional, runs Quality Gate / Container E2E
    secrets:
      chromatic-project-token: ${{ secrets.CHROMATIC_PROJECT_TOKEN }} # with visual-tests
```

`Visual Tests` runs the Storybook doctors (`pnpm doctor:storybook:web`,
`pnpm doctor:storybook:native`), builds the iOS Storybook (`pnpm build-storybook:ios`) and
runs Chromatic.

`Container E2E` (off by default) runs on an arm64 runner (`ubuntu-24.04-arm`), matching the
publish workflow's default `linux/arm64`. It sets up JavaScript with the same CodeArtifact
authentication as `Core`, then runs `make e2e-container`, which must build the production
image and run the Playwright tests against it with external services stubbed. The target
has the assumed role's AWS credentials and the exported `CODEARTIFACT_AUTH_TOKEN`,
`AWS_ACCOUNT_ID`, `AWS_CODE_ARTIFACT_DOMAIN`, `AWS_CODE_ARTIFACT_REPOSITORY` and
`REGISTRY_NAMESPACE`. On
failure it uploads `apps/web/playwright-report` as the `container-e2e-playwright-report`
artifact. Enable it only in repositories whose Makefile defines `e2e-container`.

#### Application Publish
For container applications that version with commitizen. Releases, then pushes the image,
opens the `image_tag` pull request in the infra repository and attaches `contracts/` to a
GitHub release. It runs no checks, so require them on pull requests
(`Quality Gate / Core` and `Quality Gate / Container E2E`).

```yaml
# .github/workflows/merge.yml
on:
  push:
    branches:
      - main

jobs:
  publish:
    name: Publish
    permissions:
      contents: write
      id-token: write
    uses: 24dlong/github-actions-library/.github/workflows/application-publish.yml@v7
    secrets:
      github-app-private-key: ${{ secrets.GH_WORKFLOWS_APP_PRIVATE_KEY }}
```

Variables: `ECR_REPOSITORY_URI`, `AWS_ROLE_ARN_ECR_PUSH`, `INFRA_REPOSITORY_OWNER`,
`INFRA_REPOSITORY_NAME` and, at repository level, `GH_WORKFLOWS_APP_CLIENT_ID`.

#### Deployed E2E
Post-deploy gate for GitOps-deployed applications. Call it after the deploy job
(`needs:`). For each environment whose `deployed.json` changed it checks out the
application repository at `<tag-prefix><image_tag>` (the `image_tag` in
`environments/<env>/terraform.tfvars`), installs it (`make setup-env install`, with a
CodeArtifact login first when configured) and runs `make e2e-deployed` against the live site.
It reports `Targets` and `Deployed E2E | <environment>`.

```yaml
# .github/workflows/merge-deploy.yml
jobs:
  apply:
    uses: 24dlong/github-actions-library/.github/workflows/deploy.yml@v7
    # ...
  e2e:
    name: Deployed E2E
    needs: apply
    permissions:
      id-token: write
      contents: read
      pull-requests: read
    uses: 24dlong/github-actions-library/.github/workflows/deployed-e2e.yml@v7
    with:
      app-repository: my-org/my-app
      tag-prefix: v
      github-app-client-id: ${{ vars.GH_WORKFLOWS_APP_CLIENT_ID }}
    secrets:
      github-token: ${{ secrets.GITHUB_TOKEN }}
      github-app-private-key: ${{ secrets.GH_WORKFLOWS_APP_PRIVATE_KEY }}
      E2E_PASSWORD: ${{ secrets.E2E_PASSWORD }}
```

An application that needs no CodeArtifact and no test user grants only `contents: read` and
`pull-requests: read`, passes neither `E2E_PASSWORD` nor, if its tags are the plain version,
`tag-prefix`.

Per GitHub Environment `<env>`: variable `BASE_URL` and, if the tests sign in, variable `E2E_USERNAME` and
secret `E2E_PASSWORD` (a dedicated, pre-provisioned test user; create them by hand).
The caller must pass `E2E_PASSWORD` by name as shown: the job selects the Environment, so
its value comes from there, but without the pass-through the secret resolves to an empty
string. CodeArtifact is used when the
repository variable `AWS_CODE_ARTIFACT_DOMAIN` is set; the
CodeArtifact role in `AWS_ROLE_TO_ASSUME` must trust the caller repository's `<env>`
Environment, and the GitHub App must be installed on both repositories (contents read on
the application; contents and pull request write on the caller).

`make e2e-deployed` receives `BASE_URL`, `E2E_USERNAME` and `E2E_PASSWORD` and must
install its own tooling (for example browsers). If the tests fail, the job fails with a
`ROLLBACK NEEDED` annotation, uploads the Playwright report, and opens a pull request
(`actions/terraform/tfvars-bump-pr`) setting `image_tag` back to its previous different
value in the tfvars history. The rollback PR has its own title
(`fix(deploy): roll back <env> to <tag>`), a `ROLLBACK:` description and a `fix/`
branch prefix, so it is easy to tell from a normal bump. A failure before the tests (checkout, CodeArtifact, install)
fails the job but opens no rollback.

#### JavaScript Publish
Runs `Release` (the JavaScript Publish action: quality gate, then `make publish`). When
`visual-tests` is true, `Visual Tests` runs first and gates the release: if it fails,
nothing is released. Chromatic accepts changes on the default branch. Outputs `released`
and `version`.

```yaml
# .github/workflows/merge.yml
on:
  push:
    branches: [main]

jobs:
  publish:
    permissions:
      contents: write
      issues: write
      pull-requests: write
      id-token: write
    uses: 24dlong/github-actions-library/.github/workflows/javascript-publish.yml@v7
    with:
      visual-tests: true # optional
    secrets:
      chromatic-project-token: ${{ secrets.CHROMATIC_PROJECT_TOKEN }} # with visual-tests
```

### CodeArtifact Authentication
The JavaScript setup actions (and therefore every JavaScript action above) assume
`codeartifact-aws-role-to-assume` and export these variables to the job environment:
`CODEARTIFACT_AUTH_TOKEN`, `AWS_ACCOUNT_ID`, `AWS_CODE_ARTIFACT_DOMAIN`,
`AWS_CODE_ARTIFACT_REPOSITORY`, `REGISTRY_NAMESPACE`, and (from the credentials step)
`AWS_REGION`. The consumer's registry auth script (run by `make install`) should configure
npm from `CODEARTIFACT_AUTH_TOKEN` when it is set, and fall back to
`aws codeartifact login` locally. The AWS credentials stay in the job environment for
later steps.

To fetch a token directly:

```yaml
- uses: 24dlong/github-actions-library/actions/aws/codeartifact-token@v7
  id: codeartifact
  with:
    codeartifact-aws-account-id: ${{ vars.AWS_CODE_ARTIFACT_ACCOUNT_ID }}
    codeartifact-aws-region: ${{ vars.AWS_REGION }}
    codeartifact-aws-role-to-assume: ${{ vars.AWS_ROLE_TO_ASSUME }}
    codeartifact-domain: ${{ vars.AWS_CODE_ARTIFACT_DOMAIN }}
# ${{ steps.codeartifact.outputs.token }} is masked in logs
```

### JavaScript Application Repositories
JavaScript application repositories (for example a Next.js app deployed as a container
image) keep no pipeline logic of their own. Pull requests use the JavaScript Pull Request
workflow (`javascript-pull-request.yml`, with `expo-working-directory` for monorepos that
also contain an Expo app); merges use the JavaScript Application Publish workflow below.
Step logic lives in the composite actions the workflows call.

- `actions/application/publish`: pushes the container image tagged with a released version
  (Publish Image to ECR, with CodeArtifact auth), then opens an `image_tag` bump pull
  request in the infra repository (Terraform tfvars Bump Pull Request). It takes the
  released `version` as an input and contains nothing JavaScript-specific.
- `actions/application/detect`: decides whether a released version needs its image
  published. Publishes only when a path in `paths` changed between the release tag
  (`v<version>`) and the previous `v*` tag. Writes the decision and the changed files to
  the job summary.

Both workflows read these caller repository (or GitHub Environment) variables:

| Variable | Used by | Purpose |
| --- | --- | --- |
| `AWS_CODE_ARTIFACT_ACCOUNT_ID`, `AWS_REGION`, `AWS_ROLE_TO_ASSUME`, `AWS_CODE_ARTIFACT_DOMAIN`, `AWS_CODE_ARTIFACT_REPOSITORY`, `REGISTRY_NAMESPACE` | both | CodeArtifact only: installs and the Docker build's private packages |
| `ECR_REPOSITORY_URI`, `AWS_ROLE_ARN_ECR_PUSH` | publish | ECR only: image push. The URI's account and region can differ from CodeArtifact's. |
| `INFRA_REPOSITORY_OWNER`, `INFRA_REPOSITORY_NAME`, `GH_WORKFLOWS_APP_CLIENT_ID` | publish | `image_tag` bump pull request |

#### JavaScript Application Publish
The `release` job runs JavaScript Publish (quality gate, then `make publish`). If that cut
a new version, the `detect` job (`actions/application/detect`) checks whether any of the
`paths` input changed since the previous `v*` tag. If so, the `publish` job runs
`actions/application/publish` on an arm64 runner in the `production` GitHub Environment,
tagging the image with the version (no leading `v`). Without `paths`, every release publishes.
This keeps a monorepo's mobile-only release from rebuilding the web image. Detect compares
tags, not published images: after a failed publish, re-run the job or set `force`. With a
caller job named `Publish`, the checks are `Publish / Release`, `Publish / Detect` and
`Publish / Publish`.
A different language needs its own variant that releases through its own workflow, because
a workflow path can't be chosen by an input.

```yaml
# .github/workflows/merge.yml
on:
  push:
    branches: [main]

concurrency:
  group: publish
  cancel-in-progress: false

jobs:
  publish:
    permissions:
      contents: write
      issues: write
      pull-requests: write
      id-token: write
    uses: 24dlong/github-actions-library/.github/workflows/javascript-application-publish.yml@v7
    with:
      dockerfile: apps/web/Dockerfile
      build-args: | # optional, extra build args
        SENTRY_DSN=${{ vars.SENTRY_DSN }}
      paths: | # optional, publish only when one of these changed
        apps/web
        packages
        pnpm-lock.yaml
      force: false # optional, publish regardless of paths
      # context, platform, runs-on and environment are optional
    secrets:
      github-app-private-key: ${{ secrets.GH_WORKFLOWS_APP_PRIVATE_KEY }}
```

The CodeArtifact role and the ECR push role must both trust the
`repo:<owner>/<repo>:environment:<environment>` OIDC subject for the `publish` job.

### Expo application repositories
`expo-application-publish.yml` builds an Expo app on the runner (`eas build --local` via
the spoke's `make package`) and optionally submits it (`make submit`). It is separate
from JavaScript Application Publish: different runners, secrets and job graph. iOS runs
on `macos-26` with Xcode 26.4.1 selected. Android runs on `ubuntu-26.04` with Temurin 17.
Android `timeout-minutes` is 45; iOS is 60.

The spoke's app Makefile must provide:

- `package`, with `PLATFORM` (`ios` or `android`), `PROFILE`, optional `OUTPUT` (an exact
  artifact path), and optional `OUTPUT_DIR` (a directory; the Makefile names the file
  from the build profile and writes `<dir>/.artifact-path`).
- `submit`, with `PLATFORM` and `ARTIFACT` (path relative to the app directory). It must
  queue the submission and return without waiting for the store (`eas submit --no-wait`), so a
  macOS runner is not held while Apple processes the build.

It may also provide these optional targets. The workflow skips or degrades without them:

- `release-notes`, with `RELEASE_BODY_FILE` (the GitHub release body) and
  `RELEASE_NOTES_FILE` (where to write store-facing notes). The app decides what is
  user-facing.
- `submit-status`, with `SUBMISSION_ID`: print one line `status=<STATUS>` using EAS's
  submission statuses (`FINISHED`, `ERRORED`, `CANCELED`, `IN_PROGRESS`, `IN_QUEUE`,
  `AWAITING_BUILD`). The `Submissions` job reads that line, not the exit code, because make
  turns any failed recipe into exit 2. Print nothing starting with `status=` when the
  status could not be read; five such polls in a row fail the job. The job polls it. Without it, submissions stay queued and nothing waits on them.
- `metadata` (only when the `metadata` input is on), with `RELEASE_NOTES_FILE`: push the
  store listing. The job has `APP_VERSION` and `EXPO_TOKEN` set. An optional `metadata-lint`
  target runs first so an invalid store config fails before it reaches the store.
- `handoff`, with `VERSION`, `IOS_BUILD` and `ANDROID_BUILD` (build numbers) in the
  environment: print a markdown "to ship" checklist for the job summary.
- `fingerprint` and `update`, together, for OTA updates (see "OTA updates" below).
  `fingerprint`, with `PLATFORM` (`ios` or `android`) and `APP_VERSION` in the environment:
  print the native fingerprint, the hash that is also the runtime version a build embeds.
  It must be the same before and after prebuild, or the build fails, and must not depend on
  `APP_VERSION`. `update`, with `PLATFORM` (`ios`, `android` or `all`) and `MESSAGE`: publish
  the current JavaScript and assets as an update for builds with the same fingerprint (and
  upload source maps). The job has `APP_VERSION`, `EXPO_TOKEN` and `SENTRY_AUTH_TOKEN` set.
  Without both targets every change builds natively.

`make install` must leave CodeArtifact auth in `~/.npmrc`. A local EAS build copies the
repo to a temp directory and runs its own `pnpm install` there, so a repo-local `.npmrc`
is not enough.

Keep `make install` to dependency installation. The build job runs it, so anything else
there (Playwright browsers and their system packages, linters) costs build time and disk
on every store build. Install those from the target that needs them (`test`, `lint`).

The iOS job caches CocoaPods keyed on `pnpm-lock.yaml` (and an `ios/Podfile.lock`, if the
app commits one), and the React Native core, dependencies and Hermes tarballs in
`~/Library/Caches/ReactNative` keyed on `pnpm-lock.yaml`. Both are saved right after a
successful package step, on a key miss only, so a job that fails later (for example at
submit) still warms the next run.

`Mobile / Summary` starts with a status banner. When everything succeeded it is a note; when
anything failed it is a caution that names each problem (a build, a submission that could not be
queued, a store that rejected or never finished a submission, release assets that were not
attached), links the EAS submission and the run, and is followed by a "Recover" list with the
retry steps that fit those problems. Each problem is also an `::error` annotation on the run, so
it shows on the run page without opening the summary; a failed metadata push is a warning. The
banner also appears when `Mobile / Detect` fails (the rest of the summary is skipped then). The
job never fails the run itself: the stage that failed already does.

It then reports each platform's build and submit separately (for example
"Build succeeded, submission delivered"), with the uploaded artifact name (`mobile-<platform>-<version>`),
its path and the build number eas auto-incremented to, when it logged one. The Submit cell
links the EAS submission and reads `queued`, `delivered`, `rejected` or `timed out`. A failed submit
can be retried from that artifact without rebuilding:
`make -C <app dir> submit PLATFORM=<ios|android> ARTIFACT=<path>`. The summary also links
the release assets, reports the metadata push, shows draft release notes, and ends with the
app's `handoff` checklist.

The build jobs only queue the submission. `Mobile / Submissions` then runs on Ubuntu, so waiting
for EAS and the stores costs Linux minutes instead of macOS ones (one observed iOS submission
took 55 minutes to finish), and polls the spoke's `submit-status` every minute for up to 85
minutes. It fails the run if a store rejects or
cancels a submission, and it needs `id-token: write` like the build jobs.

With `release-assets` (default true), `Mobile / Release` attaches each successful build to the
GitHub release `v<version>` as `mobile-<platform>-<version>.<ext>`, plus
`mobile-release-notes-<version>.md`, using `gh release upload --clobber`. These stay after the
90-day workflow artifacts expire and give Detect its marker (below). `Mobile / Notes` builds
the notes from the release body through the spoke's `release-notes` target and never blocks
a build. With `metadata: true`, `Mobile / Metadata` runs `make metadata` after the iOS build
succeeded and `Submissions` passed, so no What's New is pushed for a build the store rejected.
It runs on Ubuntu and is `continue-on-error`: a failed push is reported in the summary and does
not fail the run.

On Android runners the build action points `EAS_LOCAL_BUILD_WORKINGDIR` at `/mnt/eas-build`
instead of eas's default under `/tmp`, where the build failed with `Disk quota exceeded` even
though the root disk had plenty free. `df -h` is printed before and after the build.

Build jobs use the `environment` input (default `production`). The caller passes
`expo-token` and `sentry-auth-token` from `EXPO_TOKEN` and `SENTRY_AUTH_TOKEN`. The
caller job must grant `id-token: write`, `contents: write` (release assets) and
`actions: write`. A called workflow that asks for more permissions than its caller grants
fails the whole run at startup, so grant `contents: write` before moving `@v7` to a version
with release assets (7.3.0). Name the caller job `Mobile` so the checks are `Mobile / Detect`,
`Mobile / Fingerprint`, `Mobile / Notes`, `Mobile / Android`, `Mobile / iOS`, `Mobile / Update`,
`Mobile / Submissions`, `Mobile / Release`, `Mobile / Metadata` and `Mobile / Summary`.

`Detect` (the `actions/javascript/expo/detect` action) decides whether there is mobile work
(a build or an OTA update). It compares the release tag `v<version>` with the newest older
release that has `mobile-<platform>-*` (build) or `mobile-ota-<platform>-*` (update record)
assets for every requested platform (the last handled release), falling back to the previous
`v*` tag when no release has them, and acts only when a path in the
`paths` input (newline-separated pathspecs, for example `apps/mobile`) changed between them.
An empty `paths` always builds, as does `force: true`, a missing tag, or a first release.
`version` may be empty (nothing released): with `force`, the latest `v*` tag's version is
built; otherwise nothing is built. Detect writes the decision and the changed files to the
job summary. A release whose builds or update failed, or never ran, has no assets, so the next
release is compared against the last release that was handled and retries those changes. A failed
submit does not undo that: retry it from the artifact. With `release-assets` off, Detect has
no marker and compares with the previous tag only.

#### OTA updates

With `expo-updates` configured to use the native fingerprint as the runtime version, an
installed build downloads JavaScript and asset changes from EAS on launch, with no store build
or review. `Mobile / Fingerprint` (the `actions/javascript/expo/fingerprint` action; it
installs dependencies, so it needs `id-token: write` and the `environment`) runs after
`Detect` found changed paths and decides per platform:

- the spoke's `make fingerprint` equals the fingerprint of the last native build of that
  platform: **OTA update**. `Mobile / Update` runs the spoke's `make update` once on Ubuntu
  (`PLATFORM=all` when both platforms qualify) and the platform's build job is skipped;
- different, missing or unreadable: **native build**, as before. This is the fallback for
  everything it cannot decide: a missing baseline, a failed `make fingerprint`, a spoke without
  the `fingerprint` and `update` targets, `ota: false`, or `force: true`. If the job itself
  fails, `Notes`, `Android` and `iOS` still run for every requested platform.

The baseline is a release asset. `Mobile / Release` attaches
`mobile-fingerprint-<platform>-<version>.json` (`{platform, version, fingerprint}`) for each
platform it built natively, and `mobile-ota-<platform>-<version>.json` for each platform it
updated. Fingerprint compares with the newest older release that is an ancestor of the commit
and has a fingerprint asset for that platform. Only the first native build after adopting this
needs a bootstrap: until a release has a fingerprint asset, every change builds. An OTA run
needs `release-assets` on to leave a record, and without the record Detect cannot tell the
release was handled.

An OTA update does not go through `Submissions` or the store checklist, and the summary says so.
If `Mobile / Update` fails, nothing reached users; re-run the job. A lockfile-only change that
leaves the fingerprint alone also publishes an update with the same content; it is harmless.
Native changes are the only thing that need a store build, and a native change in one platform
leaves the other on OTA.

```yaml
# .github/workflows/merge.yml (after the job that runs JavaScript Application Publish)
on:
  workflow_dispatch:
    inputs:
      force-mobile:
        type: boolean
        default: false

jobs:
  mobile:
    name: Mobile
    needs: publish # empty `version` output when nothing was released
    if: ${{ !cancelled() && (needs.publish.outputs.version != '' || inputs.force-mobile) }}
    permissions:
      id-token: write
      contents: write # release assets
      actions: write
    uses: 24dlong/github-actions-library/.github/workflows/expo-application-publish.yml@v7
    with:
      working-directory: apps/mobile
      version: ${{ needs.publish.outputs.version }}
      force: ${{ inputs.force-mobile == true }}
      paths: |
        apps/mobile
        packages
        pnpm-lock.yaml
        pnpm-workspace.yaml
      # platforms, build-profile, submit, release-assets, metadata and environment are optional
    secrets:
      expo-token: ${{ secrets.EXPO_TOKEN }}
      sentry-auth-token: ${{ secrets.SENTRY_AUTH_TOKEN }}
```

The CodeArtifact role must trust `repo:<owner>/<repo>:environment:<environment>`.

### Python Library Repositories

Libraries published to CodeArtifact, such as those generated by
`cookiecutter-python-library`. The caller repository sets the variables
`AWS_CODE_ARTIFACT_ACCOUNT_ID`, `AWS_REGION`, `AWS_ROLE_TO_ASSUME`,
`AWS_CODE_ARTIFACT_DOMAIN` and `GH_WORKFLOWS_APP_CLIENT_ID`, and the secret
`GH_WORKFLOWS_APP_PRIVATE_KEY`. Its `pyproject.toml` names the registry
`codeartifact` in `[[tool.uv.index]]`.

```yaml
# .github/workflows/pull-request.yml
jobs:
  quality-gate:
    name: Quality Gate # required: it is part of the check name
    permissions:
      contents: read
      id-token: write
    uses: 24dlong/github-actions-library/.github/workflows/python-pull-request.yml@v7
```

```yaml
# .github/workflows/merge.yml
on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      republish-tag:
        description: Tag whose publish failed. Leave empty to release main.
        required: false
        type: string

jobs:
  publish:
    name: Publish
    permissions:
      contents: write
      id-token: write
    uses: 24dlong/github-actions-library/.github/workflows/python-publish.yml@v7
    with:
      github-app-client-id: ${{ vars.GH_WORKFLOWS_APP_CLIENT_ID }}
      republish-tag: ${{ inputs.republish-tag }}
    secrets:
      github-app-private-key: ${{ secrets.GH_WORKFLOWS_APP_PRIVATE_KEY }}
```

`actions/python/registry-auth` exports `UV_INDEX_CODEARTIFACT_USERNAME` and
`UV_INDEX_CODEARTIFACT_PASSWORD`, which uv reads for that index.
`actions/python/library/publish` runs `make setup-env`, then `make publish`.

### Generic Actions
#### Quality Gate
Checks out the repository and runs lint checks. Not specific to any language or technology.

```yaml
uses: 24dlong/github-actions-library/actions/quality-gate@v7
```

Requires a Makefile with the following commands implemented:

- `make setup-env`: Installs any tools required (e.g. pre-commit, checkov) and any hooks needed to run them.
- `make lint`: Runs all lint/static checks (e.g. `pre-commit run --all-files`).

Optionally, will run the following if they exist:
- `make test`: Runs any tests in the repository

The calling workflow is responsible for installing any language or tool runtime needed by
`make lint` (e.g. `actions/setup-python`, `hashicorp/setup-terraform`) before calling this
action.

#### Publish
Checks out the repository with full history (`fetch-depth: 0`), bumps the project
version with commitizen, and updates the major version tag pointer (e.g. `v1`, `v2`)
to point at the latest release. Intended to run on push to `main`. Not specific to any
language or technology. All steps are skipped when triggered by its own version-bump
commit (any commit message starting with `bump:`), to avoid retriggering itself.

```yaml
uses: 24dlong/github-actions-library/actions/publish@v7
with:
  github-app-client-id: ${{ vars.GH_WORKFLOWS_APP_CLIENT_ID }}
  github-app-private-key: ${{ secrets.GH_WORKFLOWS_APP_PRIVATE_KEY }}
```

The GitHub App must be able to bypass branch protection on the target branch, push
commits, and create tags.

#### GitHub Release
Creates a GitHub release with generated notes for an existing tag and attaches `files`
(paths or globs; one that matches nothing is ignored). Checks out the repository itself.
The job needs `contents: write`.

```yaml
- uses: 24dlong/github-actions-library/actions/github/release@v7
  with:
    tag: 1.2.3
    files: contracts/* # optional
```

#### Pull Request and Publish Workflows
Reusable workflows wrapping the two actions above, for any repository whose checks run
through make. They install no language runtime: install tools in `make setup-env` (for
example with `mise`).

`pull-request.yml` always runs `Core`, with full git history so `make lint` can compare
against the base branch. `container-e2e: true` adds `Container E2E`, which runs
`make setup-env` and then `make e2e-container` on an arm64 runner.

Name the caller job `Quality Gate`.

```yaml
# .github/workflows/pull-request.yml
on:
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  quality-gate:
    name: Quality Gate # required: it is part of the check name
    permissions:
      contents: read
    uses: 24dlong/github-actions-library/.github/workflows/pull-request.yml@v7
```

`publish.yml` bumps the version and outputs `version` (empty when nothing was released).
The caller job needs `contents: write`.

```yaml
# .github/workflows/merge.yml
on:
  push:
    branches: [main]

jobs:
  publish:
    permissions:
      contents: write
    uses: 24dlong/github-actions-library/.github/workflows/publish.yml@v7
    with:
      github-app-client-id: ${{ vars.GH_WORKFLOWS_APP_CLIENT_ID }}
    secrets:
      github-app-private-key: ${{ secrets.GH_WORKFLOWS_APP_PRIVATE_KEY }}
```

### Actions for Container Images
#### Container E2E
`actions/container-e2e` checks out the repository, runs `make setup-env`, then runs
`make e2e-container` and uploads `report-path` when it fails. Needs Docker on the runner.

```yaml
- uses: 24dlong/github-actions-library/actions/container-e2e@v7
  with:
    report-path: playwright-report # optional, uploads nothing when empty
```

`actions/container-e2e/run` is the run-and-upload part alone, for a job that has already
checked out and set up the repository, as `actions/javascript/container-e2e` does.

#### Publish Image to ECR
Builds a single-platform image with Docker Buildx and pushes it to Amazon ECR using
GitHub OIDC. Outputs the pushed `image-tag`, its `digest`, and a digest-pinned
`image-uri` (`<repository>@sha256:...`). With an immutable-tag ECR repository, deploy by
`image-tag` (a release version); re-publishing an existing tag fails at push.

```yaml
- uses: 24dlong/github-actions-library/actions/docker/publish@v7
  id: publish
  with:
    # ECR: where the image is pushed
    ecr-repository-uri: ${{ vars.ECR_REPOSITORY_URI }}
    ecr-aws-role-to-assume: ${{ vars.AWS_ROLE_ARN_ECR_PUSH }}
    ecr-aws-region: us-east-2 # optional, default is the region in ecr-repository-uri
    dockerfile: apps/web/Dockerfile
    context: .
    platform: linux/arm64 # optional, default linux/arm64
    image-tag: 1.2.3 # optional, default github.sha
    secrets: | # optional
      other_secret=${{ steps.other.outputs.value }}
    # CodeArtifact (optional): where the build installs private packages from
    codeartifact-domain: ${{ vars.AWS_CODE_ARTIFACT_DOMAIN }}
    codeartifact-aws-account-id: ${{ vars.AWS_CODE_ARTIFACT_ACCOUNT_ID }}
    codeartifact-aws-region: ${{ vars.AWS_REGION }}
    codeartifact-aws-role-to-assume: ${{ vars.AWS_ROLE_TO_ASSUME }}
    codeartifact-repository: ${{ vars.AWS_CODE_ARTIFACT_REPOSITORY }}
    codeartifact-registry-namespace: ${{ vars.REGISTRY_NAMESPACE }}
```

ECR and CodeArtifact are configured independently, so they can be in different AWS
accounts and regions. The `ecr-*` inputs are only used to push the image; the
`codeartifact-*` inputs are only used to fetch a token for the build.

When `codeartifact-domain` is set, the other `codeartifact-*` inputs are required. The
action fetches a CodeArtifact token and adds it to the build as the `codeartifact_token`
BuildKit secret. It also passes the CodeArtifact values as the build args `AWS_REGION`,
`AWS_ACCOUNT_ID`, `AWS_CODE_ARTIFACT_DOMAIN`, `AWS_CODE_ARTIFACT_REPOSITORY` and
`REGISTRY_NAMESPACE`. Consume them in the Dockerfile with
`RUN --mount=type=secret,id=codeartifact_token,env=CODEARTIFACT_AUTH_TOKEN ...`.

The calling job needs `permissions: id-token: write`. The image is pushed without
provenance/SBOM attestations because AWS Lambda rejects the resulting OCI image index;
this also means `platform` must be a single platform. Build `linux/arm64` images on an
arm64 runner (e.g. `ubuntu-24.04-arm`) to avoid slow QEMU emulation. Layer cache uses the
GitHub Actions cache (`type=gha`).

`secrets` are BuildKit secrets (`id=value` per line), consumed in the Dockerfile with
`RUN --mount=type=secret,id=<id>`; they are never written to image layers. Mask any
value you generate in an earlier step with `::add-mask::`.

The role needs `ecr:GetAuthorizationToken` plus, scoped to the repository,
`ecr:BatchCheckLayerAvailability`, `ecr:InitiateLayerUpload`, `ecr:UploadLayerPart`,
`ecr:CompleteLayerUpload`, `ecr:PutImage`, and `ecr:BatchGetImage`.

### Actions for Terraform Repositories
#### Terraform Plan
Runs `make plan ENV=<environment> INFRA_DIR=<working-directory>
TF_FLAGS="-lock=false -out=tfplan"`, comments the rendered plan on the pull
request (headed `Terraform plan for <environment>`), and uploads the plan as a build
artifact keyed by PR number and head SHA so a later apply run can reuse the exact
same plan. Intended to run on `pull_request`. The consumer Makefile must implement
`make plan` (see [The Makefile contract](ARCHITECTURE.md#the-makefile-contract)).

```yaml
uses: 24dlong/github-actions-library/actions/terraform/plan@v7
with:
  working-directory: infra
  environment: production
  aws-role-to-assume: ${{ vars.AWS_ROLE_ARN_PLAN }}
  aws-region: us-east-2
  github-token: ${{ secrets.GITHUB_TOKEN }}
  ref: ${{ needs.changes.outputs.production-ref }} # optional
  var-file: environments/production/terraform.tfvars # optional
  terraform-secrets: ${{ secrets.TERRAFORM_SECRETS }} # optional
```

`ref` is a git branch, tag, or SHA to check out before planning. Omit it to use the
triggering event's ref (the default). For GitOps deploys driven by
`environments/<env>/deployed.json`, pass the **pinned sha** from that file, not a
moving branch name like `main`.

`var-file` is passed to `make plan` as `VAR_FILE`, overriding the Makefile's own
value. Omit it to use the Makefile's default. Terraform variable overrides belong in a git-tracked
`.tfvars` file (reviewable in the plan output itself) rather than as GitHub
Environment variables -- see the Terraform GitOps Deploy section below for why
backend/role configuration is treated differently.

`terraform-secrets` is provider credentials as `KEY=VALUE` lines (for example
`NEON_API_KEY=...`), exported masked to the steps that run `make`. See
[Terraform secrets](#terraform-secrets) below. Plan, Apply and the two destroy actions all take
it, because a provider authenticates at apply time too.

#### Terraform Apply
Resolves the pull request merged into the triggering commit, finds the matching
successful plan workflow run, downloads its saved plan artifact, and applies it as-is
with `make apply ENV=<environment> INFRA_DIR=<working-directory> PLAN_FILE=tfplan`.
Intended to run on push to `main`. The consumer Makefile must implement `make apply`
with `PLAN_FILE` support.

```yaml
uses: 24dlong/github-actions-library/actions/terraform/apply@v7
with:
  working-directory: infra
  environment: production
  aws-role-to-assume: ${{ vars.AWS_ROLE_ARN_APPLY }}
  aws-region: us-east-2
  github-token: ${{ secrets.GITHUB_TOKEN }}
  plan-workflow-file: pull-request.yml
  ref: ${{ needs.changes.outputs.production-ref }} # optional
```

`plan-workflow-file` must match the file name (under `.github/workflows/`) of the
workflow that ran the Terraform Plan action for pull requests, so the apply action can
look up its completed runs via the GitHub API.

`ref` has the same meaning as on the plan action. It only affects which tree is
checked out for Terraform; plan-artifact lookup still uses the triggering commit
(`GITHUB_SHA`).

#### Terraform Deployment Pull Request
Opens (or reuses) a pull request that bumps `environments/<environment>/deployed.json`
to a given ref/sha, requesting a deployment of that environment. Idempotent: if the
environment is already at that sha, no branch or pull request is created. Designed to
be called both for a repository's lowest environment on every merge to `main`, and
later by a promotion workflow for upper environments.

```yaml
uses: 24dlong/github-actions-library/actions/terraform/deployment-pr@v7
with:
  environment: production
  ref: ${{ github.sha }}
  github-token: ${{ secrets.PERSONAL_ACCESS_TOKEN }}
  base-branch: main
```

The calling repository must have an `environments/<environment>/` directory (the
action creates `deployed.json` inside it if it doesn't exist yet). `github-token` must
be able to bypass branch protection on `base-branch` (e.g. a personal access token or
GitHub App installation token) so it can push the deployment branch and open the pull
request.

#### Terraform tfvars Bump Pull Request
Opens (or reuses) a pull request in a Terraform GitOps repository that sets one string
variable in `environments/<environment>/terraform.tfvars` — typically `image_tag` after
an application repository publishes a new container image. The target repository can
live in a different org than the caller. Idempotent: if the variable already has the
requested value, no branch or pull request is created.

```yaml
uses: 24dlong/github-actions-library/actions/terraform/tfvars-bump-pr@v7
with:
  owner: my-org # optional, default is the calling repository's owner
  repository: frontend-infra
  environment: production
  variable: image_tag # optional, default image_tag
  value: ${{ needs.publish.outputs.image-tag }}
  pr-title: "chore(deploy): bump production image_tag" # optional, also the commit message
  pr-description: Extra text above the generated body # optional
  branch-prefix: bump # optional, default bump
  github-app-client-id: ${{ vars.GH_WORKFLOWS_APP_CLIENT_ID }}
  github-app-private-key: ${{ secrets.GH_WORKFLOWS_APP_PRIVATE_KEY }}
```

The GitHub App must be installed on the target repository with contents and pull request
write permissions. The action only rewrites the text after `=` on the matching line (so
`terraform fmt` alignment is kept) and appends the variable if it is absent; it fails if
the tfvars file does not exist. The target is checked out into `.tfvars-bump-target/`, so
the caller's workspace is untouched.

Merging the pull request only changes tfvars. Deploying it still goes through the target
repository's own GitOps trigger (`environments/<env>/deployed.json`), so that repository's
merge workflow must request a deployment when tfvars change. The commit and pull request
title are `chore(deploy): bump <environment> <variable>` so that a squash merge still
produces a conventional commit that the infra repository's version bump picks up (which
in turn opens the deployment pull request).

#### Release
Reusable workflow (`release.yml`) for Terraform GitOps repositories. It runs Publish
(`publish.yml`, job `Create Version`) and, when a version was created, Terraform
Deployment Pull Request (job `Request Deployment`) for `environment` (default
`production`) against `base-branch` (default `main`). Planning and applying then happen in
the repository's Deploy workflows. The caller job needs `contents: write` and
`pull-requests: write`. Outputs `version`.

```yaml
# .github/workflows/merge.yml
on:
  push:
    branches: [main]
    paths:
      - infra/**

jobs:
  release:
    permissions:
      contents: write
      pull-requests: write
    uses: 24dlong/github-actions-library/.github/workflows/release.yml@v7
    with:
      github-app-client-id: ${{ vars.GH_WORKFLOWS_APP_CLIENT_ID }}
      environment: production # optional
    secrets:
      github-app-private-key: ${{ secrets.GH_WORKFLOWS_APP_PRIVATE_KEY }}
```

#### Terraform GitOps Deploy
Reusable workflow (`deploy.yml`) that detects which `environments/<env>/deployed.json` files
changed, then fans out one job per environment. Each job sets
`environment: <env>` so that GitHub Environment variables and required
reviewers apply, then runs Terraform Plan (on pull request) or Terraform Apply
(on merge) against the **pinned sha** from that file.

This is the recommended way to wire plan/apply in an infra repo. Composite
actions cannot own this graph: they cannot declare jobs, a matrix, or
`environment:`.

The consuming repo keeps a thin wrapper for the trigger only. Adding an
environment is `environments/<env>/` (two git files) plus a GitHub
Environment named `<env>` (five variables) — no workflow copy-paste.

Required layout, split by whether a value shows up in the `terraform plan`
diff before it takes effect (safe as a PR-reviewable git file) or takes
effect before any plan exists, such as which state file gets written or
which AWS identity CI assumes (needs the admin-gated bar of a GitHub
Environment variable):

- `environments/<env>/deployed.json` with a `sha` field (directory name **is**
  the GitHub Environment name) — the GitOps trigger.
- `environments/<env>/terraform.tfvars` — Terraform variable overrides for
  that environment (e.g. `environment`, resource naming, tags). Passed to
  Terraform Plan automatically as `VAR_FILE`. Terraform Apply does not need
  it: it replays the saved binary plan, which already encodes the values
  used to produce it.
- GitHub Environment `<env>` variables: `AWS_ROLE_ARN_PLAN`,
  `AWS_ROLE_ARN_APPLY`, `STATE_BUCKET`, `STATE_KEY`, `STATE_REGION`. These
  control where this environment's Terraform state is written and what AWS
  identity CI assumes -- both resolved before any plan is generated, so a
  git file would let any approved PR silently redirect them with no
  plan-diff visible for review. Keeping them here means changing them
  requires GitHub Environment/repo admin access, not just a PR approval.

```yaml
# .github/workflows/pull-request-deploy.yml
name: Deploy Plan Workflow

on:
  pull_request:
    branches:
      - main
    paths:
      - "environments/**/deployed.json"

permissions:
  contents: read

jobs:
  plan:
    uses: 24dlong/github-actions-library/.github/workflows/deploy.yml@v7
    permissions:
      id-token: write
      contents: read
      pull-requests: write
      actions: write
    secrets:
      github-token: ${{ secrets.GITHUB_TOKEN }}
    with:
      command: plan
      working-directory: infra
```

```yaml
# .github/workflows/merge-deploy.yml
name: Deploy Apply Workflow

on:
  push:
    branches:
      - main
    paths:
      - "environments/**/deployed.json"

permissions:
  contents: read

jobs:
  apply:
    uses: 24dlong/github-actions-library/.github/workflows/deploy.yml@v7
    permissions:
      id-token: write
      contents: read
      actions: read
      pull-requests: read
    secrets:
      github-token: ${{ secrets.PERSONAL_ACCESS_TOKEN }}
    with:
      command: apply
      working-directory: infra
      plan-workflow-file: pull-request-deploy.yml
```

`plan-workflow-file` must be the **caller** workflow file name (the wrapper
above), not `deploy.yml`. Plan artifacts attach to the caller run,
and Terraform Apply looks up that run by workflow file name.

The caller must grant permissions on the `uses:` job; reusable workflows cannot
escalate them. That permission block does not grow with environment count.

#### Terraform Destroy
Reusable workflow (`destroy.yml`) that destroys **application** Terraform (`infra/`) after a
typed confirmation and a GitHub Environment approval. Composite actions
cannot own this graph: they cannot declare jobs or `environment:`.

Flow:

1. `confirm` — fail immediately unless `confirmation` equals
   `expected-confirmation` exactly. No AWS.
2. `plan-destroy` — `environment: <environment>` (e.g. `production`), assumes
   `vars.AWS_ROLE_ARN_PLAN`, runs `make plan` with `-destroy`, prints the
   plan, uploads a same-run artifact. Uses the same concurrency group as
   GitOps Deploy so plan/apply and destroy cannot overlap.
3. `destroy` — `environment: <environment>` (pass
   `destroy-<env>` so state and the destroy role match the Terraform
   environment; default is `destroy`). This job waits for required
   reviewers. Assumes `vars.AWS_ROLE_ARN_DESTROY` and runs
   `make apply PLAN_FILE=tfplan`.

The consuming repo keeps a thin `workflow_dispatch` wrapper. OIDC roles are
**not** destroyed here; they live in a separate Terraform root applied
locally.

Required GitHub Environment `destroy-<env>` (in addition to `<env>` used
for plan), e.g. `destroy-production`:

- Required reviewers (configure in the GitHub UI; cannot be set from repo files)
- Deployment branches restricted to `main` (recommended)
- Variables: `AWS_ROLE_ARN_DESTROY`, plus the same `STATE_BUCKET` /
  `STATE_KEY` / `STATE_REGION` as the Terraform environment being destroyed
  (a job can only use one GitHub Environment)

Do not put `AWS_ROLE_ARN_APPLY` on `destroy-<env>`, and do not put
`AWS_ROLE_ARN_DESTROY` on `<env>`. No AWS access keys.

The consumer Makefile must implement `make plan` (honors `TF_FLAGS` and
`ENV`) and `make apply` (honors `PLAN_FILE=tfplan` to replay a saved plan).
`make setup-env` is also required.

```yaml
# .github/workflows/terraform-destroy.yml
name: Destroy Application Infrastructure

on:
  workflow_dispatch:
    inputs:
      environment:
        description: Terraform environment to destroy (must match environments/<env>/)
        required: true
        type: string
        default: production
      confirmation:
        description: Type exactly DESTROY <project>/<environment>
        required: true
        type: string

permissions:
  contents: read

jobs:
  destroy:
    uses: 24dlong/github-actions-library/.github/workflows/destroy.yml@v7
    permissions:
      id-token: write
      contents: read
      actions: write
    with:
      working-directory: infra
      environment: ${{ inputs.environment }}
      confirmation: ${{ inputs.confirmation }}
      expected-confirmation: DESTROY example-app-infra/${{ inputs.environment }}
```

No GitHub App secrets. Caller must grant `id-token: write` (OIDC),
`contents: read`, and `actions: write` (plan artifact).

#### Terraform secrets
Some Terraform providers read a credential from the environment (the Neon provider reads
`NEON_API_KEY`). `deploy.yml` and `destroy.yml` take one optional secret for all of them:
`TERRAFORM_SECRETS`, holding `KEY=VALUE` lines, one credential per line:

```
NEON_API_KEY=napi_...
```

- **Secrets only.** Region, sizes, names, the image tag and state coordinates stay in
  `environments/<env>/terraform.tfvars` and the Terraform variables, in git, where a change
  shows in the plan. A new credential is a new line in the secret; no workflow change.
- **A GitHub Environment secret, per environment.** Create `TERRAFORM_SECRETS` on each
  `<env>` Environment (Settings, Environments). The deploy and destroy jobs already select
  that Environment, so each environment's own value applies: a second environment can use
  another Neon organization or other credentials.
- **The caller must pass it by name**, as with `E2E_PASSWORD`:

  ```yaml
  secrets:
    github-token: ${{ secrets.GITHUB_TOKEN }}
    TERRAFORM_SECRETS: ${{ secrets.TERRAFORM_SECRETS }}
  ```

  The name is upper snake case because it must equal the Environment secret's name. A
  caller that does not pass it, or an Environment without it, gets an **empty string and no
  error**: that is the failure behind the `E2E_PASSWORD` fix (commit `0a5574b`). Pass it in
  every caller that plans, applies or destroys: `pull-request-deploy.yml` (plan),
  `merge-deploy.yml` (apply) and `terraform-destroy.yml`.
- **Fail fast.** `terraform-secrets-required: true` (a non-secret input; a job `if:` cannot
  read secrets) stops the run at its first step with "TERRAFORM_SECRETS is empty" instead of a
  provider authentication error halfway through a plan. Set it where the config needs a key.
- **Masked.** The composite action `actions/terraform/export-secrets` masks every value
  (the runner only masks the whole secret, not the pieces of it) before exporting it, and never
  prints a value. A malformed line fails with its number, not its content.
- **Who cannot read it.** Dependabot and fork pull requests get no secrets, so a plan there has
  no credentials; the deploy pull requests are opened by a GitHub App from inside the repository.
- Existing callers are unaffected: the secret is optional.

#### Release migrations
A release that changes the database schema migrates it as part of the deploy. The schema
target travels with the image, so it is written in git, reviewed in the deploy pull request
and applied before the new image takes traffic:

1. **Publish** (`application-publish.yml`) runs the application's optional `make migration-head`
   (`IMAGE` is the pushed image; it prints the head, for example by running
   `python -m app.platform.migrate head` in that image) and opens the infra
   pull request with `image_tag` **and** `migration_revision` in one commit
   (`tfvars-bump-pr`, input `extra-variables`).
2. **Request deployment** (`release.yml`, `deployment-pr` input `copy-from-tfvars`) copies
   `migration_revision` from `terraform.tfvars` at that sha into `deployed.json` as `migration`.
3. **Deploy** (`deploy.yml`): when `deployed.json` has a `migration`, the `migrate` job runs first
   (`actions/terraform/migrate`, on `ubuntu-24.04-arm`, because it
   runs the arm64 release image) and the apply waits for it. It checks out the application at
   the release tag (`app-repository`, `tag-prefix`, the same GitHub App as the deployed E2E) and
   runs its `make migrate`. A failed migration blocks the
   apply. A plan never migrates.
4. **Roll back** (`deployed-e2e.yml`, `application/rollback`): the rollback pull request sets
   `image_tag` and `migration_revision` back together. The database is not downgraded.

The application owns what `make migrate IMAGE=<image> MIGRATION=<revision>` does (Alembic, Prisma, a script). The contract
(see [ARCHITECTURE.md](ARCHITECTURE.md#release-migrations)): only move forward; do nothing, and
succeed, when the database is already ahead of the image; fail without touching the database
when the target is not the image's own head; be safe to run again; print no secrets.

The `migrate` job reads GitHub Environment variables `AWS_ROLE_ARN_MIGRATE` (a role that can
read the migrate secret and pull the image, nothing else), `MIGRATE_SECRET_ID` (the secret
holding the owner role's direct URL) and `ECR_REPOSITORY_URI`. Nothing changes for a repository
whose `deployed.json` has no `migration`.

#### Terraform Plan Destroy / Apply Destroy
Composites used by the destroy reusable workflow. Prefer calling the
reusable workflow rather than these directly.

```yaml
- uses: 24dlong/github-actions-library/actions/terraform/plan-destroy@v7
  with:
    working-directory: infra
    environment: production
    aws-role-to-assume: ${{ vars.AWS_ROLE_ARN_PLAN }}
    aws-region: us-east-2

- uses: 24dlong/github-actions-library/actions/terraform/apply-destroy@v7
  with:
    working-directory: infra
    environment: production
    aws-role-to-assume: ${{ vars.AWS_ROLE_ARN_DESTROY }}
    aws-region: us-east-2
```

#### Detect Deploy Targets
Lists `environments/<env>/deployed.json` files changed in the triggering pull
request or push, reads each pinned `sha`, and emits a matrix JSON. Used by the
GitOps Deploy reusable workflow; also usable on its own if a repo needs a
custom job graph.

```yaml
- uses: 24dlong/github-actions-library/actions/terraform/detect-deploy-targets@v7
  id: detect
  with:
    github-token: ${{ secrets.GITHUB_TOKEN }}
```

Outputs:

- `matrix`: `{"include":[{"environment":"production","ref":"<sha>"},...]}` for
  `strategy.matrix`
- `any`: `true` if at least one environment file changed

## Contributing

### Initial Setup
Run `make setup-env` after cloning the repository.

### Requirements
Contributions must conform to (conventional-commit)[http://conventionalcommits.org] standards.

### Helpful Commands

`make setup-env`: to install `pre-commit` and any neccesary plugins
`make lint`: to run linting tools

### Technologies
This repository uses:
- **GitHub Actions** - No suprise here. The library contains it's own workflows, to run quality
checks on Pull Requests and publish new versions whenever key changes are pushed to the `main`
branch.
- **Makefile** - To minimize necessary knowledge of the repository's tools, all necessary
commands are implemented in a `Makefile`
- **Pre-commit & commitizen** - Ensures code quality before commits are made. Requires a one-time install by running `make setup-env`
