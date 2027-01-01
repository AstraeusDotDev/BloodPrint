# Agent instructions

## Project scope

The README describes a native Blood design-to-print pipeline: CAD, slicing, firmware simulation and verifiable virtual printing. Treat this as an unimplemented scope proposal, not evidence of an existing tool or hardware capability. Start simulation-first: a proposed initial acceptance test is a small, invented geometric model that produces deterministic slice and virtual-print evidence with pinned inputs and outputs. Reject malformed or ambiguous input; do not connect or send commands to physical equipment as part of the fixture.

## Coordination and evidence

- Use the existing configured Beads project binding as the canonical work record. Discover it locally or through an already authorized interface; if unavailable, retain a clear read-only blocker. Do not initialize another database, create a claim, or infer execution permission from this document.
- Bloodstone is a durable receipt and checkpoint evidence boundary, not identity or execution authority. Keep separate inert shadow observations non-runnable; retain exact original pins and independently verified results.
- Shared BloodSpark CLI/MCP integration is planned. If an interface is configured, verify its actual version, help, permissions, and supported capabilities rather than guessing commands. Otherwise fall back to the existing authorized read-only binding; no separate scheduler.
- Capture intent, acceptance criteria, exact source/input references, permitted effects, owner and next action. Preserve repository language conventions, verify the installed toolchain before code, and use small offline synthetic fixtures. Hand back exact revisions, test outcomes, artifact digests, uncertainty and the next eligible step through the existing authorized coordination route, without requiring manual relay.
- Reconcile the original task, attempt, receipt and independently observed effect before any retry. Hold on ambiguous evidence; never borrow a replacement receipt. No hardware activation, deployment or provider use follows from a fixture passing.
- Keep public commits free of internal project identifiers, private links, private host paths, operational details, credentials and personal data. Do not invent functionality, test results, dependencies or licenses.
