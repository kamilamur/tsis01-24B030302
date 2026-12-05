# Testing, security and quality

## Automated checks
Browser automation has not been completed. Do not treat this as a passing automated test.

## Manual user testing
On 2026-12-05 the author reported PASS for 12 checks of iteration 1: Kazakh, Russian and English switching; section navigation; project CTA; each of the four project entries; Telegram link; privacy statement; and 375 px layout. These are author-reported results, not independently verified results. Screenshot paths must be confirmed before citing evidence. Testing with another person, hosted-site checks remain pending.

## Defects and corrections
The author requested a change from KK to KZ/КЗ. Iteration 2 implements the visible label change while preserving kk test identifiers and language metadata. On 2026-12-05 the author reported PASS for five iteration 2 checks: KZ/КЗ labels, language persistence, back-to-top link, Tab navigation and mobile layout. See T-13–T-17 in tests.csv. Full regression, independent user testing and hosted checks remain pending.

## HTTPS, input validation, secrets, authentication, failure handling, backup
The inspected code uses an HTTPS Telegram URL and no login or contact form. User-input validation is not applicable to the current interface; saved language values are restricted to en, ru and kk. Storage failures are caught. Hosting HTTPS and broken links must be checked after deployment. Review the entire public repository and commit history for secrets. Git commits provide source version history.
