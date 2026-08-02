# Security Policy

BenchLocal-Results is primarily a static site and a local publishing tool. It does not operate a hosted backend or intentionally process user credentials.

## Reporting a vulnerability

Please do not disclose security vulnerabilities in a public issue.

If GitHub private vulnerability reporting is available for this repository, use it. Otherwise, contact the maintainer privately through the [Scorp1o117 GitHub profile](https://github.com/Scorp1o117).

Please include:

- the affected file, workflow, or revision;
- a concise description of the impact;
- reproducible steps or a minimal proof of concept;
- any suggested mitigation.

## Scope

Relevant reports may include vulnerabilities in:

- publisher scripts and data-processing logic;
- GitHub Actions or repository automation;
- generated site code that creates a security risk;
- dependency or configuration handling.

Incorrect benchmark data, ordinary rendering bugs, and broken external model links should be reported as regular issues instead.

## Supported versions

The \`main\` branch and the latest published release receive maintenance attention. Older revisions may not receive security fixes.

Please allow reasonable time for investigation before public disclosure.
