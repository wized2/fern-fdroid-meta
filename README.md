# fern-fdroid-meta

Isolated F-Droid metadata and reproducibility testing for **[Fern](https://github.com/wized2/Fern)**.

This repo exists so experimental F-Droid CI, metadata drafts, and build checks never touch the production `wized2/Fern` repository.

## Contents

- `metadata/com.endroid.fern.yml` — current F-Droid package metadata
- `.github/workflows/` — CI that validates and builds

## CI workflows

| Workflow | What it does |
|----------|----------------|
| **Metadata quick validate** | Fast YAML + consistency checks (version, commit SHA, flavor) |
| **F-Droid metadata lint** | Installs `fdroidserver`, runs `fdroid readmeta` + `fdroid lint` |
| **F-Droid build + APK checks** | JDK 17 + Android SDK, downloads upstream release APK, verifies `AllowedAPKSigningKeys`, runs `fdroid build`, uploads logs/APKs as artifacts |

All three run on every push to `main` and on PRs (build is the heavy one, ~15–40 min).

## Production sources

- App: https://github.com/wized2/Fern
- Official metadata target: https://gitlab.com/fdroid/fdroiddata (personal fork: `wized2/fdroiddata`)

## Safety rule

Never open experimental F-Droid / CI branches into `wized2/Fern` main or beta. Use **this** repo instead.
