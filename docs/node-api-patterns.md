# Node.js AI API Patterns

## Request validation

Use a schema library such as Zod before model calls. AI endpoints usually receive free-form input, so validation should reject missing context, unsupported modes, and oversized payloads early.

## Structured outputs

Prefer JSON schemas for tasks such as classification, routing, extraction, and scoring. Structured outputs are easier to test, store, and display in a product UI.

## Review gates

Not every AI result should be fully automated. Enterprise workflows often need an approval step when risk is high, confidence is low, or the action has customer impact.

## Observability

Track:

- request latency
- model/provider used
- token or credit cost
- validation failures
- user acceptance or rejection
- retry rates

## Deployment

Keep model keys in environment variables, add health checks, and isolate provider-specific code behind small service modules so the product can switch providers later.
