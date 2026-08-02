# Contributing to BenchLocal-Results

Thank you for helping improve BenchLocal-Results. Contributions are welcome in documentation, data integrity, accessibility, internationalization, publishing automation, tests, and model-result maintenance.

## Before you start

- For a substantial change, open an issue first so the scope and data policy can be discussed.
- Keep pull requests focused and explain the user-facing or maintainer-facing impact.
- Do not add results, links, logos, or other assets whose provenance or license is unclear.

## Development environment

The publisher requires Node.js 20 or newer.

\`\`\`bash
npm test
npm run check
\`\`\`

Use \`npm run build\` when generated catalog data, model pages, or the homepage need to be refreshed. Run the full check suite before opening a pull request.

## Data and generated files

- Raw test runs are the source evidence and must not be silently modified or deleted.
- Normalized snapshots under \`publisher/data/models/\` are the canonical site data.
- Files under \`data/\`, \`models/\`, and other generated locations should be regenerated with the publisher tools instead of edited by hand.
- A result contribution should identify the model artifact, upstream model, benchmark suites, variant, hardware, backend, sampling parameters, run provenance, and any relevant limitation.
- Do not guess model or artifact URLs. Leave an uncertain link empty and explain the uncertainty.
- Replacing an existing result requires explicit evidence and the publisher's replacement flow.

## Pull requests

Please include:

- a concise summary of the change;
- the commands used for validation;
- screenshots for meaningful visual changes;
- links or provenance for new evaluation data;
- notes about compatibility, generated files, and limitations.

A pull request that changes generated output should include the source snapshot or the command that regenerated it. Maintainers may ask for revisions when a result cannot be independently traced.

## Commit and review expectations

Use clear, focused commits. Keep unrelated formatting changes out of data or generated-page changes. Reviewers will prioritize correctness, provenance, reproducibility, accessibility, and long-term maintainability.
