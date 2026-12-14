# Security

Report vulnerabilities privately to `hello@vibelaunch.live`. Keep sign-in details, private source and visitor data out of public issues and reports.

## Review changes

- This package contains two skills, documentation and connector metadata. Review new executable code, dependencies and permission changes separately.
- Keep the production endpoint and OAuth scope unchanged unless separately reviewed. Never store authentication data or customer files in the repository.
- Use a branch and pull request. Inspect the entire staged file list and diff, including generated files. Local ignore rules cannot prevent every accidental disclosure.
- Keep GitHub secret scanning and push protection enabled. Scan the full history with Gitleaks before each release and resolve any findings.

If a secret becomes public, revoke or rotate it immediately. Clean up the history and account for existing copies. Never include the exposed value in a report or pull request.
