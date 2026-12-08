# fern-fdroid-meta

Isolated F-Droid metadata and reproducibility testing for **[Fern](https://github.com/wized2/Fern)**.

This repo exists so experimental F-Droid CI, metadata drafts, and build checks never touch the production `wized2/Fern` repository.

## Contents

- `metadata/com.endroid.fern.yml` — current F-Droid package metadata (mirrors the GitLab `wized2/fdroiddata` branch)
- Optional local test scripts / notes for `fdroid lint` and `fdroid build`

## Production sources

- App: https://github.com/wized2/Fern
- Official metadata MR target: https://gitlab.com/fdroid/fdroiddata (or the personal fork `wized2/fdroiddata`)

## Safety rule

Never open PRs or push experimental F-Droid/CI branches into `wized2/Fern` main/beta. Use this repo instead.
