# Publishing Culsma Language Support

## Trusted Publishing

The [Marketplace publisher](https://marketplace.visualstudio.com/manage/publishers/culsma/trustedpublishing)
trusts the GitHub Actions workflow `release.yml` in `culsma/culsma-vscode`
with the environment `marketplace`. The environment allows the branch
`main` and tags matching `v*.*.*`. Keep these names in sync with the
[Trusted Publishing policy](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#publish-with-github-actions-and-trusted-publishing).
Only the publishing job can request an OIDC token. No Marketplace PAT is needed.

## Stable releases

1. Set the same version in `package.json`, `package-lock.json`, and
   `CHANGELOG.md`. Add reviewed notes in `release-notes/vX.Y.Z.md`.
2. Run `npm ci`, `npm test`, `npm run list-package`, and `npm run package`
   with Node.js 22 or later. Check representative files and the VSIX contents,
   including the licenses and artwork.
3. Merge to `main`. Push a new `vX.Y.Z` tag at the reviewed commit.
   If a branch shares the name, push the explicit `refs/tags/vX.Y.Z` ref.
4. Follow [Release](https://github.com/culsma/culsma-vscode/actions/workflows/release.yml).
   It checks the tagged commit belongs to main, runs grammar tests, creates
   the GitHub Release and uploads the same VSIX to Marketplace. Success requires
   the public stable version and SHA-256 to match the GitHub asset.

## Retry or backfill

Run **Release** from `main` with the existing tag and leave the preview option
off. An existing public stable GitHub Release supplies its original VSIX.
If Marketplace verification times out, check the publisher dashboard for
rejection details or pending verification. A retry accepts a duplicate version
only when the public checksum matches. Keep the original tag and release intact.

## GitHub previews

The preview checkbox is available for existing tags without a release. It packages
a pre-release VSIX and skips Marketplace publication. Pushing a new `vX.Y.Z`
tag always starts the stable workflow.
