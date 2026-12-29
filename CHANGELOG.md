# Changelog

All notable changes to this repository are documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). There are no tags or releases, so entries are grouped by date.

## [Unreleased]

Nothing since 2020-02-03. Dependabot dependency bump PRs (2020 to 2023) are open and were never merged.

## [2020-02-03]

### Changed

- The hard-coded list of characters was replaced by a request to `/api/people`, and `src/setupProxy.js` forwards `/api`
  to `https://swapi.co` in development (`http-proxy-middleware` added).

## [2020-01-31]

### Added

- App bootstrapped with Create React App.
- Hard-coded list of Star Wars characters, sorted by name, each shown in its eye color with a "delete" button (`Person`), and a dropdown listing
  everyone with a remove button (`Dropdown`).
