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

After publishing a release, `./scripts/check.sh --release` (needs `gh`) verifies it: tag without `v`, not a draft, the assets and the manifest version.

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
