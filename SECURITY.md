# Security Policy

## Supported Versions

Security updates are applied to the latest code on the `main` branch.

| Version / Branch | Supported |
| :--- | :--- |
| `main` (`1.0.x`) | Yes |
| Older commits / tags | No |

## Reporting a Vulnerability

Do **not** open a public GitHub issue for security vulnerabilities.

Instead, report vulnerabilities privately via
[GitHub Security Advisories](https://github.com/asteroidcrib729/demo-fastapi/security/advisories/new).
Please include:

- A description of the vulnerability and its potential impact.
- Minimal reproduction steps or a proof of concept.
- The affected file, endpoint, or dependency version.

## Response Expectations

- **Acknowledgement:** Within 3 business days.
- **Triage & status update:** Within 7 business days.
- **Fix & disclosure:** Coordinated privately once a patch is verified.

## Security Practices

- Database credentials (`DATABASE_URL`, `DIRECT_URL`) stay in `.env.local` locally or in Render environment settings;
  never commit them.
- Runtime queries use read-only transactions, parameterized SQL, a 5-second connection timeout, and a 5-second
  statement timeout.
- Automated checks run CodeQL, Bandit, Ruff security rules (`S`), `pip-audit`, Dependency Review, Dependabot, and
  Gitleaks secret scanning.
