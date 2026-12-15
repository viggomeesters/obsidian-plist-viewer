# Contributing

Thanks for helping improve PLIST Viewer.

## Development checks

Run these before submitting changes:

```bash
npm ci
./scripts/check.sh
```

`./scripts/check.sh` is the one local check: manifest and version rules, a clean `npm ci`, build, tests, Obsidian lint, bundle and privacy scans, and the type check. It needs Node with npm and `jq`, and checks the working tree, so commit or stash first. Enable the pre-push hook once per clone:

```bash
git config core.hooksPath .githooks
```

For manual testing, copy or symlink the repository into `.obsidian/plugins/plist-viewer/` in a test vault, reload the app, and open `.plist` and `.mobileconfig` fixtures.

## Security boundaries

Changes must preserve the v0.1 read-only model:

- no profile installation or activation
- no MDM enrollment, provisioning, signing, or certificate trust decisions
- no file write-back for inspected `.plist` or `.mobileconfig` files
- no binary plist conversion output files
- no runtime network APIs
- no runtime clipboard APIs
- no dynamic code execution

Use synthetic fixtures. Do not commit private profile, certificate, Wi-Fi, VPN, or MDM content.

## Releasing

Only the maintainer, or an agent the maintainer asked to release. With the version bump and the changelog section (heading `## [0.1.3] - <date>`, with the brackets) merged to `main`:

- Dry run (everything except tag and publish): `./scripts/release-local.sh 0.1.3 --dry-run`
- Release: `./scripts/release-local.sh 0.1.3` builds from a clean clone of `main`, runs `./scripts/check.sh`, tags, publishes `main.js`, `manifest.json`, `styles.css` and `SHA256SUMS.txt`, and reads the release back with `./scripts/check.sh --release` (tag without `v`, not a draft, the assets and the manifest version).
- The release workflow in `.github/workflows` is not used while GitHub Actions is unavailable.
