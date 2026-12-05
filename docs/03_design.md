# Design

## Sitemap and wireframes
One page with eight anchor-linked sections: intro, education, subjects, activities, projects, plans, contact and privacy. Editable sitemap and desktop/mobile wireframes are to be added in docs/diagrams/.

## UML diagrams
Planned editable diagrams: visitor language-switching sequence and component diagram showing HTML, CSS, JavaScript, localStorage and external Telegram link.

## Architecture and page structure
src/index.html provides semantic page structure and required test markers. src/style.css provides visual styling and responsive layout. src/script.js contains three translation dictionaries and renders text, navigation and cards using DOM methods. No backend or database is required.

## Navigation
Anchor links connect all eight sections. The main project CTA links to projects; iteration 2 includes a skip link and back-to-top link.

## Language switching
Buttons retain lang-kk, lang-ru and lang-en test IDs. The render function updates the HTML language, title, navigation, section content and aria-pressed state. KZ/КЗ is the visible label for Kazakh, while kk remains the language code.

## Storage
localStorage stores portfolioLanguage. Invalid saved values are ignored and storage access is wrapped in try/catch; English is the default.

## Design decisions and trade-offs
1. Static single-page architecture: simple free deployment and no server-side credentials, but JavaScript is needed to render essential content.
2. Shared translation dictionaries: consistent layout and easier maintenance, but every content change requires reviewing three translations.
3. Local language preference: convenient across reloads, but unavailable when storage is blocked; default language remains usable.

## Reused components
No external UI library or photo is referenced in the inspected HTML. The visual identity uses a text monogram and custom CSS.
