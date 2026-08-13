# endo/desk — Agent Entry Point

The canonical and complete agent system prompt, evidence contract, citation rules, JSON schemas, Daily Brief prompt, clinical-entry prompt, media rules, publication gates, app expectations, and disclaimer are maintained in:

## [`ENDODESK-AGENT.md`](./ENDODESK-AGENT.md)

Do not generate or publish endo/desk clinical content from this short compatibility file alone.

Minimum non-negotiable requirements:

1. **Always cite** every published clinical or research item.
2. **Always show uncertainty** as low, moderate, or high with a reason.
3. **Add authoritative media pointers** for technique-, anatomy-, imaging-, and device-heavy content.
4. Use the source order **AAE → JOE → IEJ → Cohen’s → ESE → systematic reviews/RCTs → FDA**; for a US regulatory claim, the exact FDA record is controlling.
5. Never invent a citation, DOI, URL, dose, concentration, figure number, product benefit, or regulatory status.
6. Keep generated content in draft until human clinical review.
7. Treat the app as decision-support only—not diagnosis or prescribing.

App architecture, operation, and testing are documented in [`README.md`](./README.md) and [`AUDIT.md`](./AUDIT.md).
