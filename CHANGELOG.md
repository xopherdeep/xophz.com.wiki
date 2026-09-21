# CHANGELOG

## [2026-09-18]

### Added
- **Online Showcase Links**: Added live web app and online portal links across 9 plugin catalog entries (`nook-phone`, `xp-engine`, `kitchen-synk`, `glowitheflow`, `yellow-links`, `fresh-mints`, `phone`, `youmeos`, and `midnight-nerd`).
- **Midnight Nerd YouMeOS Spark Link**: Configured deep link for Midnight Nerd to launch as a standalone YouMeOS spark.

## [2026-09-12]

### Changed
- **Card Vault Commercial Pricing Alignment**: Updated Card Vault catalog entry in `compassCatalog.ts` to Option C pricing ($99/yr) and updated market equivalent comparison to Card Dealer Pro / BinderPOS.

## [2026-09-09]

### Added
- **YouMeOS Sparks Suite Redesign**: Redesigned `/sparks` following the Quantum Table-of-Contents architecture (`MSparksHero`, `MSparksCatalog`, `CompassSparkModal`).
- **56+ Authentic YouMeOS Sparks**: Implemented modular data catalog (`app/data/sparks/`) covering all authentic sparks from YouMeOS/Eumaeus across 7 categories (`Gateways`, `Gadgets`, `Goodies`, `Games`, `System`, `VIP`, `WebSparks`).
- **Direct Standalone PWA Deep-Links**: Configured all spark launch links to open in direct PWA mode (`https://www.youmeos.com/spark/:id/?fullspark=true`), bypassing the desktop OS chrome for standalone execution.
- **REST Catalog Synchronization**: Integrated live REST catalog sync in `useSparks` querying `https://www.youmeos.com/wp-json/xophz/v1/sparks` with static fallback.
- **Native SVG Assets**: Deployed 140+ native spark vector SVGs into `/public/icons/sparks/` for crisp 1:1 parity with the OS.
- **Luminescent Brand Color Glows**: Replaced dark directional backdrop shadows with omnidirectional, luminous glow filters (`drop-shadow(0 0 14px color)`) matching each spark's individual brand color on cards and modal artwork.
- **Interactive Card Theming**: Dynamically tinted card hover borders, halos, and title hover colors using each spark's brand color token.

## [2026-08-03]

### Added

- Added dedicated **My Compass Suite** page (`/compass`) bridging Xophz, My Compass Consulting, and the Xophz-COMPASS software suite.
- Added dedicated **YouMeOS Sparks** page (`/sparks`) showcasing spatial OS widgets, games, productivity tools, and system applications.
- Created `useCompassPlugins` composable containing the catalog of 30+ Xophz-COMPASS plugins and network sync handlers.
- Created `useSparks` composable containing the directory of 50+ YouMeOS Sparks and live endpoint sync.
- Updated global navigation in `app.vue` and `useProfileData.ts` to include **Compass** and **Sparks** links across desktop header, mobile drawer, and bottom app bar.

```meta
title: "Platform Changelog"
date: "2026-09-09"
type: article
tags: [changelog, platform, updates, releases]
summary: "Chronological record of feature additions, architectural migrations, and release milestones for xophz.com."
crosspost: false
```
