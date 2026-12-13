# Changelog

All notable changes to this project will be documented in this file.

The format is based on **[Keep a Changelog](https://keepachangelog.com/en/1.1.0/)**, and this project adheres to **[Semantic Versioning](https://semver.org/spec/v2.0.0.html)**.

---

## [Unreleased]

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.32] - 2026-12-13

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-13). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.31] - 2026-12-06

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-06). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.30] - 2026-11-22

- Refresh supported npm dependency and security tooling baselines; preserve runtime API contracts (weekly maintenance, 2026-11-22).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.29] - 2026-10-28

- Restore approved self-hosted CI for trusted push/manual events, with per-job admission guards, credential-free checkout, bounded execution and workflow regression coverage. Keep production OIDC publication on GitHub-hosted runners.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.28] - 2026-10-25

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-25). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.27] - 2026-10-18

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-18). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.26] - 2026-10-11

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-11). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.25] - 2026-10-04

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-04). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.24] - 2026-09-28

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-28). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - Bound npm publication to the exact prepared `main` commit after successful push-triggered CI.
  - (placeholder)

- **Fixed**
  - Moved reviewed CI to explicit GitHub-hosted runners with package-manager caching disabled and added exact-branch manual validation.
  - (placeholder)

- **Security**
  - Removed the npm write-token path, added a fail-closed npm 11.5.1-or-newer OIDC guard, and denied fork PR code access to self-hosted CI.
  - Refreshed compatible dependency locks to retain the current audited baseline.
  - Added fail-closed source and npm-package admission for the administrative contributor registry and pinned the CI/CD runtime to Node.js 24.18.0 LTS.
  - (placeholder)

## [1.0.23] - 2026-07-12

- **Added**
  - (placeholder)

- **Changed**
  - Adopted `@plasius/schema@^1.2.18` as the shared RFC 5646 language-tag
    validator and made RTL script matching case-insensitive for task `#28`.

- **Fixed**
  - Rejected malformed language tags at configuration, switching, translation,
    and bundle boundaries before they can affect runtime state or URLs.

- **Security**
  - (placeholder)

## [1.0.22] - 2026-06-22

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.21] - 2026-06-22

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.18] - 2026-06-01

- **Added**
  - Added runtime configuration for legacy and page-bundle endpoints so consumers can target environment-specific translation hosts without patching package source.
  - Documented logical bundle authoring guidance, deterministic overlay expectations, and backend-served page-bundle consumption patterns for `@plasius/translations`.

- **Changed**
  - Bounded the in-memory page-bundle cache with a 5-minute default TTL and documented how consumers can tune or disable that cache.
  - Clarified `en-GB` fallback, readiness, and fallback-bundle reporting semantics for bundle-scoped consumers.

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.17] - 2026-05-13

- **Added**
  - (placeholder)

- **Changed**
  - Refreshed dependencies to the latest stable published versions.
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.16] - 2026-04-21

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.15] - 2026-04-21

- **Added**
  - Added bundle-aware language loading for logical page paths such as `frontend/app-shell` and `frontend/routes/about`.
  - Added React readiness metadata (`readyState`, `isReady`, `requiredBundles`, `error`) for bundle-scoped loading flows.

- **Changed**
  - Preserved the legacy flat `/i18n/{language}` loader while introducing `/language/{language}/{bundlePath}` bundle loading.
  - Documented the `site.i18n.page-bundles.enabled` rollout contract and bundle merge semantics.

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.14] - 2026-04-11

- **Added**
  - Added bundle-aware language loading for logical page paths such as `frontend/app-shell` and `frontend/routes/about`.
  - Added React readiness metadata (`readyState`, `isReady`, `requiredBundles`, `error`) for bundle-scoped loading flows.

- **Changed**
  - Preserved the legacy flat `/i18n/{language}` loader while introducing `/language/{language}/{bundlePath}` bundle loading.
  - Documented the `site.i18n.page-bundles.enabled` rollout contract and bundle merge semantics.

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.13] - 2026-04-02

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.12] - 2026-03-04

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.9] - 2026-02-28

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.8] - 2026-01-22

- **Added**
  - (placeholder)

- **Changed**
  - Restore `main`, `module`, and `types` fields alongside the export map for dual ESM/CJS support.
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.7] - 2025-09-25

- **Added**
  - Increased the number of languages supported to be BCP47 language codes friendly.

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.6] - 2025-09-25

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.5] - 2025-09-24

- **Added**
  - (placeholder)

- **Changed**
  - package.json update to include:
    - "sideEffects": false,
    - "files": ["dist"],
  - package.json removed:
    - "main": "./dist/index.cjs",
    - "module": "./dist/index.js",
    - "types": "./dist/index.d.ts",

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.4] - 2025-09-17

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [1.0.3] - 2025-09-17

- **Fixed**
  - CD Pipeline now reordered to include version correctly into change log.

## [1.0.2] - 2025-09-17

- **Added**
  - Code coverage

## [1.0.1] - 2025-09-17

- **Added**

  - Initial public release of `@plasius/translations`.

- **Changed**

  - N/A (initial release)

- **Fixed**
  - N/A (initial release)

---

## Release process (maintainers)

1. Update `CHANGELOG.md` under **Unreleased** with user‑visible changes.
2. Bump version in `package.json` following SemVer (major/minor/patch).
3. Move entries from **Unreleased** to a new version section with the current date.
4. Tag the release in Git (`vX.Y.Z`) and push tags.
5. Publish to npm (via CI/CD or `npm publish`).

> Tip: Use Conventional Commits in PR titles/bodies to make changelog updates easier.

---

[Unreleased]: https://github.com/Plasius-LTD/translations/compare/v1.0.32...HEAD
[1.0.1]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.1
[1.0.2]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.2
[1.0.3]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.3
[1.0.4]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.4
[1.0.5]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.5
[1.0.6]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.6
[1.0.7]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.7
[1.0.8]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.8

## [1.0.8] - 2026-02-11

- **Added**
  - Initial release.

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)
[1.0.9]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.9
[1.0.12]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.12
[1.0.13]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.13
[1.0.14]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.14
[1.0.15]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.15
[1.0.16]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.16
[1.0.17]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.17
[1.0.18]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.18
[1.0.21]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.21
[1.0.22]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.22
[1.0.23]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.23
[1.0.24]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.24
[1.0.25]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.25
[1.0.26]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.26
[1.0.27]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.27
[1.0.28]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.28
[1.0.29]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.29
[1.0.30]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.30
[1.0.31]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.31
[1.0.32]: https://github.com/Plasius-LTD/translations/releases/tag/v1.0.32
