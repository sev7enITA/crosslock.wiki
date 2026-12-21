| Workflow | Coverage |
| --- | --- |
| [CI checks](https://github.com/sev7enITA/crosslock/actions/workflows/checks.yml) | JavaScript syntax, cross-store matching, library status, and synchronization regressions |
| [Browser QA](https://github.com/sev7enITA/crosslock/actions/workflows/browser-qa.yml) | The 1.3.0 candidate loads the packaged ZIP in Chromium on Windows, macOS and Linux. Tests cover both carts, bundles, private alerts, credential handling, expiry and revocation using synthetic libraries |
| [Security](https://github.com/sev7enITA/crosslock/actions/workflows/security.yml) | CodeQL analysis of JavaScript and npm audit of the locked development dependencies |

Automated browser checks use disposable profiles. For public listings and disposable guest carts, use the additional live checks described in the [README](https://github.com/sev7enITA/crosslock#quality-and-security-checks). The 1.3.0 candidate also passed live guest-cart tests with synthetic libraries, and Gemini Carbon reran the packaged fixture suite. [Candidate checks](https://github.com/sev7enITA/crosslock/pull/2/checks).

Use [private vulnerability reporting](https://github.com/sev7enITA/crosslock/security/advisories/new) for a security issue. The [security policy](https://github.com/sev7enITA/crosslock/security/policy) explains what to include. Keep your Steam key, GOG cookies, and personal library data private.
