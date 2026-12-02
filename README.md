# Bright Steps — منصة ياسر التعليمية

A responsive, bilingual (Arabic/English) Grade 2 learning platform published with GitHub Pages.

## App structure
- `index.html`: page structure and navigation.
- `styles.css`: visual design system and responsive layouts.
- `app.js`: language switching, story reader, quizzes, progress, analytics and parent tools.
- `content.js`: editable catalogue for stories, practice activities and curriculum unit slots.
- `sw.js`: app-shell offline cache.
- `manifest.webmanifest`: installable PWA metadata.

## Current capabilities
- Child-friendly Bright Steps visual identity and illustrated hero.
- Arabic / English toggle with RTL/LTR layout.
- Curriculum roadmap placeholders for OUR LITERACY WORLD G2 SE.
- Original English reading stories with browser speech synthesis (US English voice when available).
- General practice quizzes, instant feedback and star rewards.
- Local progress dashboard, parent summary and JSON backup.
- JSON content import for temporary preview; persistent additions should be added to `content.js`.
- Offline app-shell caching through the service worker.

## Textbook accuracy
The curriculum slots are intentionally placeholders. Do not invent or attribute lesson text, vocabulary, stories or questions to the textbook. Populate them only from the supplied OUR LITERACY WORLD, G2 SE, KSA Edition source.

## Data and privacy
Progress is stored in this browser's localStorage. It is not a secure parent account and does not sync across devices. The browser's available speech voice determines narration quality. Imported JSON content is session-only unless also committed to `content.js`.

## Daily content workflow
1. Add new entries to `stories`, `practice`, or `curriculum` in `content.js`.
2. Keep story and practice text in English; use the separate Arabic title field where needed.
3. For textbook lessons, use exact content from the supplied source.
4. Commit the changes to `main`; GitHub Pages will rebuild from the repository's configured source.

## Deployment
GitHub Pages is configured to publish the repository's selected branch after commits. Allow the Pages workflow to finish before checking the live site.
