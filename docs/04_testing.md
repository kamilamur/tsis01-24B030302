# Testing, security and quality

## Automated checks
On 2026-12-06, automated static checks were executed on the local iteration 2 archive using Node.js and Python/BeautifulSoup. Results:

```text
PASS | JavaScript syntax (Node.js)
PASS | Three language buttons
PASS | Eight required sections
PASS | UTF-8 and viewport
PASS | Local CSS and JS exist
PASS | Translation keys match
PASS | Four projects and descriptions per language
PASS | Static anchor targets exist
PASS | No images missing alt
PASS | No insecure HTTP URLs
PASS | No obvious credential patterns
PASS | No common HTML injection sinks
PASS | No forms or password inputs
13/13 passed
```

Evidence: [automated checks](evidence/automated_checks.txt). Chromium navigation was blocked by the execution environment; browser automation remains unverified. These checks do not cover the deployed server or Git history.

## Manual user testing
On 2026-12-05 the author reported PASS for 12 checks of iteration 1: Kazakh, Russian and English switching; section navigation; project CTA; each of the four project entries; Telegram link; privacy statement; and 375 px layout. These are author-reported results, not independently verified results. Screenshot paths must be confirmed before citing evidence. Later hosted and independent checks are recorded below.

## Defects and corrections
The author requested a change from KK to KZ/КЗ. Iteration 2 implements the visible label change while preserving kk test identifiers and language metadata. On 2026-12-05 the author reported PASS for five iteration 2 checks: KZ/КЗ labels, language persistence, back-to-top link, Tab navigation and mobile layout. See T-13–T-17 in tests.csv. Full regression beyond the reported checks remains pending.

## HTTPS, input validation, secrets, authentication, failure handling, backup
The inspected code uses an HTTPS Telegram URL and no login or contact form. User-input validation is not applicable to the current interface; saved language values are restricted to en, ru and kk. Storage failures are caught. HTTPS and the Telegram link passed author-reported hosted checks; a comprehensive broken-link audit remains pending. Review the entire public repository and commit history for secrets. Git commits provide source version history.

## Hosted and independent testing (6 December 2026)
The author reported PASS for HTTPS access, English, Russian, Kazakh, styling, Telegram and mobile access at https://kamila-portfolio.rf.gd. A friend tried the published website and reported no problems and positive visual feedback; no detailed independent test log was supplied. See [deployment evidence](06_deployment.md) for screenshot paths. These results were reported by the author, not independently reproduced by the assistant.
