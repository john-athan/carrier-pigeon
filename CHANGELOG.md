# Changelog

All notable changes to Carrier Pigeon. The format follows Keep a Changelog, and the
versions follow Semantic Versioning. Earlier releases are described in their
GitHub release notes.

## [Unreleased]

## [1.1.5] - 2026-12-12

### Changed
- The popup says the unpinned values change every minute, which is what the alarm does, not on every page load
- Write a real README and add a social card
- The shared render script now reads whether a page renders transparent, so it is the same file everywhere
- One extension layout: src/ holds exactly what ships, the store zip is src/ plus LICENSE, tests live in test/, and the shared render, package and CI files replace the local copies
- Fleet base from oss-kit: dependabot generated from the repo's kinds, runtime versions in pin files that CI reads, and what else the fleet now requires here (licence, check script, Info.plist as version source)
- A changelog, so oss release writes each version's notes there like the other extensions
- Store icon: the pigeon at 96px in a transparent 128px frame

## [1.1.4] - 2026-11-16

### Changed
- New icon: a carrier pigeon with a die tied to its leg
