# AI Exchange 06 — AI Review

- Date: 2026-12-05
- Tool: ChatGPT
- Model: GPT-6.2
- Stage: AI Review

## Exact prompt

Проведи финальный AI Review исходного кода сайта TSIS. Оцени качество HTML, CSS и JavaScript, безопасность, доступность, мультиязычность и соответствие требованиям задания. Предложи улучшения и укажи их приоритет.

сразу файлом скинь

## Complete response

### Final AI Review — TSIS #01

Проверены исходные файлы архива `TSIS_website_iteration2.zip`: `src/index.html`, `src/style.css`, `src/script.js`. Это статический анализ кода, а не независимое браузерное тестирование.

| Area | Findings | Assessment |
|---|---|---|
| HTML | Semantic header, nav, main, sections and footer; UTF-8, viewport, title; eight required data-section markers | Meets inspected structural requirements |
| CSS | Responsive grid, mobile media query, flexible sizing, visible keyboard focus, reduced-motion support | Good foundation; contrast and actual viewport behavior need verification |
| JavaScript | Translation dictionary, native event listeners, textContent, validated stored language and storage exception handling | Functional design; render function should be decomposed in future |
| Security | Static content, no login or forms, HTTPS Telegram URL, no external scripts in inspected HTML, textContent instead of HTML injection | Low apparent client-side attack surface; hosting and full repository not audited |
| Accessibility | Skip link, native buttons and links, aria-pressed, focus-visible, reduced-motion support | Positive features; screen-reader and contrast testing pending |
| Multilingual support | English, Russian and Kazakh dictionaries; dynamic document language and title; required lang-kk, lang-ru and lang-en test IDs | Required language markers present |
| Privacy | Privacy section describes local language storage, external Telegram and possible hosting logs; decorative monogram instead of portrait | Appropriate design; author must confirm consent to public contact details |

### Recommendations

| ID | Priority | Recommendation | Verification |
|---|---|---|---|
| R06 | High | Verify HTTPS and absence of broken links after InfinityFree deployment | Open public URL and follow links |
| R07 | High | Check public repository and history for credentials and unintended personal information | Manual repository inspection |
| R08 | High | Test all three languages on desktop and mobile, including 375px width, with an independent user | Record actual results and screenshots |
| R09 | Medium | Measure text contrast and test screen-reader navigation; give the language button group an explicit group role and descriptive accessible button names | Accessibility inspection and keyboard/screen-reader tests |
| R10 | Medium | Add a noscript message because main content is populated by JavaScript | Disable JavaScript and verify fallback message |
| R11 | Medium | Split render() into smaller functions for navigation, content and language controls | Review changes and rerun regression tests |
| R12 | Low | Move repeated color values into CSS custom properties | Inspect CSS and compare appearance |

### Review of previous improvements

- R01: Language persistence is implemented using localStorage with exception handling. Recommended to retain.
- R02: Keyboard navigation is supported by native controls, visible focus and a skip link. Recommended to retain.
- R03: Back to Top is implemented as an anchor link. Recommended to retain.
- R04: Visible KZ / КЗ labels are implemented while preserving the standard kk language code and lang-kk test identifier. Recommended to retain this corrected approach.
- R05: A personal portrait is not necessary for the current design. The monogram is a privacy-preserving alternative. Recommended not to add a portrait; final decision belongs to the author.

### Conclusion

The inspected source meets the main structural and multilingual requirements discussed for TSIS #01. The student reported 12 passing first-iteration tests and five passing second-iteration tests (17/17 total). These are student-reported results, not independently executed tests. Full assignment compliance cannot yet be certified: deployment, independent user testing, accessibility checks, repository inspection and final submission artifacts remain to be verified. No source code was modified during this review.

## Output used

Static code review findings and prioritized recommendations for docs/05_ai_review.md and final release checks.

## Problems and changes

The long render function and JavaScript-dependent content were identified as maintainability and resilience limitations. Accessibility improvements and deployment checks were proposed. No new implementation changes were made in this exchange.

## Verification

The three source files were inspected directly from the iteration 2 ZIP archive. Existing manual test results were reported by the student. New recommendations remain pending until actually implemented or tested. The student should record final decisions and evidence in the review and testing documents.
