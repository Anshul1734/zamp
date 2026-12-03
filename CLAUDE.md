# Rules for this repo
- ROADMAP.md is the spec. Follow its phases in order; run each phase's acceptance checks before committing.
- Money is Decimal, never float. Every amount displayed uses en-IN formatting with ₹.
- The LLM never makes decisions. decide.py is a pure, unit-tested function of rule results.
- Every rule has a stable ID, a plain-English message and evidence. No silent failures: a stage error becomes
  NEEDS_REVIEW/SYSTEM_ERROR, never a crash.
- Don't break the demo: after any pipeline change, run the golden tests (`make test`).
- Log every assumption in docs/ASSUMPTIONS.md as one line with a reason.
- Never commit secrets. .env is gitignored; .env.example lists the variables.
- Free tiers only: never add a service that needs paid credits or a card. Tests never call a live API (cache mode).
- Never hard-code an LLM model ID; read it from env.
- Keep the UI copy non-technical: write for an AP manager, not an engineer.
