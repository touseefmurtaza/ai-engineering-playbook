# Next.js AI Product Patterns

## Server boundaries

Use server routes for model calls, secret keys, document parsing, and database writes. Keep the client focused on interaction, state, and presentation.

## Streaming UX

Streaming is useful for long-running generation, but it should not replace good product states. Users still need clear progress, retry behavior, and final result actions.

## AI transparency

Show enough context for users to trust the output:

- the input used
- confidence or quality indicators
- assumptions
- review status
- final action taken

## Data handling

Avoid sending unnecessary private data to model providers. Redact sensitive fields, scope retrieval to the user's permissions, and log only what the team can safely retain.
