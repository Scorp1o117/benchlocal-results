# BenchLocal-Results agent and maintainer guidance

## Project invariants

- Treat raw evaluation evidence as immutable.
- Treat \`publisher/data/models/\` as the canonical normalized data source.
- Regenerate \`data/\`, \`models/\`, and homepage output with the publisher scripts; do not hand-edit generated result pages.
- Preserve the distinction between max score and effective score.
- Preserve thinking and no-thinking variants as separate source records when both exist.
- Never invent model, artifact, publisher, or upstream URLs.
- Keep the fixed-hardware and non-academic-evaluation disclaimer visible.

## Required validation

For code, data, or generated-page changes, run:

\`\`\`bash
npm test
npm run check
\`\`\`

Run \`npm run build\` before validation when source snapshots or page-generation logic changed.

## Change discipline

Keep changes focused. Do not rewrite historical scores without explicit replacement evidence. When adding a model result, record the exact model file, benchmark suites, hardware, backend, sampling parameters, variant, run provenance, and relevant limitations.
