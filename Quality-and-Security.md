| Workflow | Coverage |
| --- | --- |
| [CI checks](https://github.com/sev7enITA/crosslock/actions/workflows/checks.yml) | JavaScript syntax, cross-store matching, library status, and synchronization regressions |
| [Browser QA](https://github.com/sev7enITA/crosslock/actions/workflows/browser-qa.yml) | Loads the 1.3.0 package in Chromium on Windows, macOS and Linux. Tests cover both carts, bundles, private alerts, credential handling, expiry and revocation using synthetic libraries |
| [Security](https://github.com/sev7enITA/crosslock/actions/workflows/security.yml) | CodeQL analysis of JavaScript and npm audit of the locked development dependencies |

Automated browser checks use disposable profiles. Version 1.3.0 also passed live guest-cart tests with synthetic libraries, and Gemini Carbon reran the packaged fixture suite. Signed-in tests on Vivaldi for macOS covered updates to both carts without a page reload. [Automated checks](https://github.com/sev7enITA/crosslock/pull/2/checks) · [Signed-in cart tests](Cart-Alerts).

Use [private vulnerability reporting](https://github.com/sev7enITA/crosslock/security/advisories/new) for a security issue. The [security policy](https://github.com/sev7enITA/crosslock/security/policy) explains what to include. Keep your Steam key, GOG cookies, and personal library data private.
