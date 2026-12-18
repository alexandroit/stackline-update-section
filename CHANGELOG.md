# Changelog

## 1.0.5 - 2026-12-18

- Development and build dependencies moved to fixed releases: `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140008).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 7).

## 1.0.4 - 2026-11-04

- Update development dependency constraints and CI runtimes for reviewed security advisories.
- Preserve the public runtime API; validate the packed package with the existing consumer tests.


## [1.0.1] - 2026-09-28

- Organize package documentation, preserve API and migration examples, and add Stackline community links.
- Improve package discovery keywords with precise domain terms and `stackline`.
- Pin GitHub Actions release tooling and require an explicit missing-version response before publication.


## 1.0.0 - 2026-08-27

- Preserve the callable CommonJS updater, enumerable `.parse`, falsey-content
  short circuit, LF behavior, exact append/prepend separators, and historical
  `update-section.js` deep entry from `update-section@0.3.3`.
- Correct `.parse` so `hasEnd` reflects a real match, missing-end `endIdx` is
  inclusive, and end markers before the selected start are ignored.
- Replace argument-count-sensitive section insertion with bounded array
  reconstruction for sections exceeding 100,000 lines.
- Add an ESM facade, TypeScript 3.9/current declarations, and Node 12-24
  compatibility coverage without runtime, peer, or optional dependencies.
