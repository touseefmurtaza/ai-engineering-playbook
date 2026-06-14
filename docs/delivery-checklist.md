# AI Feature Delivery Checklist

## Discovery

- Define the user workflow the AI feature improves.
- Identify the source data and permission boundaries.
- Decide whether outputs are suggestions, automations, or final decisions.
- Define failure modes and escalation paths.

## Prototype

- Build a working UI with realistic sample data.
- Use deterministic logic first if model calls are not required yet.
- Add a clear loading, empty, success, and error state.
- Log prompts, inputs, and structured outputs in development.

## Evaluation

- Create a small golden dataset.
- Score outputs for accuracy, completeness, tone, and safety.
- Track regressions when prompts or models change.
- Keep manual review for high-risk workflows.

## Production

- Add authentication and rate limits.
- Add input validation and output schema validation.
- Add observability for latency, cost, and quality.
- Document fallback behavior when model calls fail.
