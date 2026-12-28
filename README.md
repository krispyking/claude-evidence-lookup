# Evidence Lookup

A skill-only Claude plugin for clinicians and researchers. It gives a short, cautious summary of published evidence about a named biomarker or compound, showing the evidence tier and the sources.

This is **not clinical decision support and not medical advice**. It does not diagnose, treat, prescribe, recommend a dose, interpret personal health data, or replace a qualified professional.

## What it does

- Uses three explicit evidence tiers: Tier 1 human RCT; Tier 2 animal or case series; Tier 3 theoretical or mechanistic.
- Always shows the tier, cites the source, and separates what the evidence says from its limitations.
- Applies contraindication gates before giving a general evidence summary.
- Says "not enough evidence" or "no verifiable citation" when that is the honest answer.
- Stops and redirects personal health questions without collecting personal health data.

The skill has no MCP server, no connector, no upload and no external API. It does not search a live database and must not claim to have done so.

## Scope

For a clinician or researcher asking a general, non-patient-specific question while preparing a consult or journal club. It is not a consumer tool and must not be used for diagnosis, treatment, prescribing or individual dosing.

Version 0.1.0, skill-only pilot. Source: `plugins/ai-plugins/evidence-lookup` in `krispyking/claude-evidence-lookup`.
