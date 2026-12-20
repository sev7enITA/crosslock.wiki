| Workflow | Coverage |
| --- | --- |
| [CI checks](https://github.com/sev7enITA/crosslock/actions/workflows/checks.yml) | JavaScript syntax, cross-store matching, library status, and synchronization regressions |
| [Browser QA](https://github.com/sev7enITA/crosslock/actions/workflows/browser-qa.yml) | Real Chromium loads the extension and exercises both carts, bundle coverage, the popup, and purchase controls using store-page fixtures and synthetic libraries |
| [Security](https://github.com/sev7enITA/crosslock/actions/workflows/security.yml) | CodeQL analysis of JavaScript and npm audit of the locked development dependencies |

Automated browser checks use disposable profiles. For public listings and disposable guest carts, use the additional live checks described in the [README](https://github.com/sev7enITA/crosslock#quality-and-security-checks). Live storefront changes and account-specific data remain separate from fixture coverage.

Use [private vulnerability reporting](https://github.com/sev7enITA/crosslock/security/advisories/new) for a security issue. The [security policy](https://github.com/sev7enITA/crosslock/security/policy) explains what to include. Keep your Steam key, GOG cookies, and personal library data private.
