# Releasing

Releases ship directly from the `edge` branch. Do not create `release/vX.X.X` version branches.

## Preferred: Jenkins (`teamcity-plugin`)

**Prerequisites:** Jenkins credentials configured on the controller:
- `engineering-manager-github-app` — GitHub App credential with `contents:write` on `veertuinc/teamcity-anka-cloud`.
- `jetbrains-marketplace-token` — JetBrains Marketplace [permanent token](https://plugins.jetbrains.com/author/account) (My Tokens).

Uploads go to [Anka Build Cloud](https://plugins.jetbrains.com/plugin/33114-anka-build-cloud) (`pluginId` `33114`, XML ID `teamcity_anka-build-cloud-teamcity-plugin`) via the [Plugin Upload API](https://plugins.jetbrains.com/docs/marketplace/plugin-upload.html). Marketplace must allow that XML ID (update the listing if it still expects `teamcity_ankaCloud`).

### Release steps

1. Confirm that `CI / Test`, `CI / Checkstyle`, and `CI / SpotBugs` pass on the plugin `edge` commit you want to release.
2. Open the Jenkins job [`teamcity-plugin`](https://jenkins.veertu.com/job/teamcity-plugin/) (fixed to `teamcity-wrapper` `edge`, root `Jenkinsfile`), select **Build with Parameters**, set **`RELEASE_VERSION`** to the new version (`1.12.2` or `v1.12.2`), check **`PUBLISH_RELEASE`**, and start the build.
3. Before the live tests, Jenkins will:
   - Check out the latest `teamcity-anka-cloud` `edge` commit after the wrapper checkout
   - Reject the build if tag `vX.X.X` already exists
   - Write `RELEASE_VERSION` into `pom.xml`, `server/pom.xml`, `agent/pom.xml`, `common/pom.xml`, `build/pom.xml`, `teamcity-plugin.xml`, and `README.md`
   - Commit `Bump version to X.Y.Z` and push it to plugin `edge`
4. After all live tests pass, Jenkins will:
   - Verify that `teamcity-anka-cloud` `HEAD` matches `origin/edge` and that tag `vX.X.X` still does not exist
   - Create and push annotated tag `vX.X.X` on that version commit
   - Publish a GitHub Release `vX.X.X` with `target/anka-build-cloud-teamcity-plugin-X.X.X.zip`
   - Upload the same zip to JetBrains Marketplace (Stable)

If the tests fail, the version commit is already on `edge` and the tag is not. Re-run the same `RELEASE_VERSION`. The bump is skipped, the tests run again, and a passing run publishes that commit. Do not pick a new version unless you mean to publish that new version.

## Manual fallback

1. Bump the plugin version on `edge` in every hardcoded location:
   ```bash
   ./scripts/bump-version.sh <new-version>
   # Example: ./scripts/bump-version.sh 1.12.0
   ```
   This updates `pom.xml`, `server/pom.xml`, `agent/pom.xml`, `common/pom.xml`, `build/pom.xml`, `teamcity-plugin.xml`, and `README.md`. Changing only the root `pom.xml` is not enough — the build will still produce the old version.
2. Run `mvn package` and confirm `{repo root}/target/anka-build-cloud-teamcity-plugin-<version>.zip` was produced.
3. Test the zip on a TeamCity server.
4. Commit and push the version bump to `edge`, create and push annotated tag `vX.X.X` on `edge`, publish the GitHub Release with the zip, and upload the zip to JetBrains Marketplace (Stable).

## Automation

The default branch is `edge`. Releases do not use `release/vX.Y.Z` branches. Follow the Preferred section.

1. Required checks must be green on the `edge` commit: `CI / Test`, `CI / Checkstyle`, `CI / SpotBugs`. `ci.yml` runs on pull requests and on push to `edge`.
2. Next security version is the latest release tag plus one patch. Put that value in `RELEASE_VERSION`.
3. Trigger Jenkins job `teamcity-plugin` with `PUBLISH_RELEASE=true` and `RELEASE_VERSION=X.Y.Z`. Jenkins checks out plugin `edge`, commits that version, tests, then publishes.
4. Wait until the build finishes. If it fails after the version commit, re-run the same `RELEASE_VERSION`. Do not start a second version in the same attempt.
5. Jenkins uses the configured `engineering-manager-github-app` and `jetbrains-marketplace-token` credentials. Never paste tokens into logs or commits.
