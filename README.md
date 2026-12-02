# Bright Steps — منصة ياسر التعليمية

Static GitHub Pages application.

## Current features
- Arabic / English interface with RTL/LTR switching.
- Approved visual hero artwork at `assets/bright-steps-hero.svg`.
- Curriculum, stories, parent progress and settings sections.
- Local progress storage and JSON backup/reset.
- PWA manifest and service worker for offline app-shell caching.

## Important curriculum status
The app shell is ready, but the textbook content is intentionally not fabricated. To populate every unit, lesson, story, vocabulary item and question accurately, use the actual `OUR LITERACY WORLD`, `G2 SE`, `KSA EDITION` book source supplied by the owner.

## Data and security limitations
- Progress is stored in the current browser's localStorage; it is not an account, secure authentication, or cross-device synchronization.
- The parent report is a local view, not a protected parent login.
- Offline mode caches the app shell and hero asset; it does not make unprovided textbook media available offline.

## Deploy
GitHub Pages deploys from the configured branch after commits to `main`.
