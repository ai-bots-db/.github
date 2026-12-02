# Security Policy

## Reporting a vulnerability

Please **do not** open a public issue for security problems.
Use **GitHub private vulnerability reporting** on the affected repository (Security tab → "Report a vulnerability"),
for example [ai-bots-db](https://github.com/ai-bots-db/ai-bots-db/security/advisories/new).

We aim to acknowledge reports within 3 days and to fix confirmed issues as quickly as possible.

## Important limitation

User-agent strings are easily faked. Treat user-agent matching as identification, not authentication.
Verify with official IP ranges, reverse DNS or Web Bot Auth signatures when trust matters.
