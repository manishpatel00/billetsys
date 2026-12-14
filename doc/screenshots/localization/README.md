# English/German localization screenshots

Review screenshots for [PR #267](https://github.com/mnemosyne-systems/billetsys/pull/267).

These browser captures use the PR's React UI and real Quarkus APIs with disposable,
seeded H2 data. The capture harness supplies the demo account through Quarkus
`@TestSecurity` and stubs Keycloak initialization in the browser. Application data,
translations and rendered page content come from the application. The email is the
actual Qute output captured through Quarkus `MockMailbox`.

The browser changed **Language** from **English** to **Deutsch**, saved the profile,
and reloaded it. Both `/api/profile` and `/api/app/session` returned `de` afterward.
All names, messages and addresses shown are demo data. User-entered ticket content
retains its original language.

## English profile

The language setting defaults to English for an existing account.

![English profile with the Language setting](01-profile-english.png)

## Saved German profile

After saving and reloading, navigation, field labels, country names and controls
use German, while the account's entered values stay intact.

![German profile after saving and reloading Deutsch](02-profile-german.png)

## German ticket detail and reply editor

The ticket page shows translated navigation, ticket metadata, message controls
and rich-text editor labels. The ticket title remains user-entered text.
Server-provided message dates retain their existing English format, and the
browser-native file picker follows the capture browser's English locale.

![German ticket detail and reply editor](03-ticket-german.png)

## German ticket notification

The recipient's saved language selects the notification labels, ticket status
and reply instructions. This preview is generated locally; mail delivery is mocked.

![Rendered German ticket notification](04-email-german.png)
