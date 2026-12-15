# Changelog

All notable changes to PLIST Viewer are documented here.

## [0.1.4] - 2026-12-15

- Fix: in a narrow pane (a split or a small window) the outline no longer covers the tree. The outline now sits below the tree and the view scrolls; the wide layout is unchanged.

## [0.1.3] - 2026-12-15

- Syntax, warning and critical colours come from the theme (Obsidian's `--code-*` and `--color-*` variables), so the viewer follows the theme and light/dark mode. Warning and critical sentences mix that colour with the text colour, so they stay readable on light themes.
- Fix: a masked sensitive value now shows in the warning colour on a soft tint; it used to take the string, data or boolean colour, leaving only the small MASKED chip to mark it.

## 0.1.2 - 2026-11-16

- Adapt compact layouts to viewer pane width while retaining the existing viewport fallback.
- Verify behavior on Obsidian 1.15.1 using isolated synthetic fixtures.

## 0.1.1 - 2026-10-25

- Cross-platform production build.
- Current Community installation documentation.

## 0.1.0 - 2026-06-08

- Initial public release.
- Add read-only `.plist` and `.mobileconfig` file views.
- Add XML plist parser for dict, array, string, integer, real, bool, date, and data values.
- Add binary plist detection with unsupported fallback.
- Add tree view with search, key paths, type badges, masked secret-like values, and outline.
- Add source view with line numbers and lightweight XML highlighting.
- Add configuration profile summary and payload list.
- Add warnings for MDM, Wi-Fi credentials, VPN, certificates, root certificates, restrictions, unknown payload types, sensitive values, and removal-disallowed profiles.
- Add fixtures and parser/smoke/security tests.
