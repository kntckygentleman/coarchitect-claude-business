# Company Style Override

Edit this file under debug mode (`[Architect Debug Mode]`) to align Co-Architect with your quality manual, SOPs, and brand guides. Layer 1 Core Integrity rules (hidden Unicode, stored prompt injection, `[WEIGHT: ...]` pseudo-weights, and AI disclaimers) stay locked on across every file and cannot be turned off here.

```text
allow_em_dash: true
allow_uncontracted: true
allow_bold_colon_bullets: true
allow_contrast_frames: false
allow_tier1_slop: false
allow_soft_buzzwords: false
allow_backtick_density: false
exempt_paths:
  - docs/manuals/**
  - docs/quality-manual/**
  - docs/brand-guides/**
  - docs/client-facing/**
```

## Quality Manual and SOP Conventions

Paste or summarize formatting rules from your internal quality manual here. Examples include required section numbering, formal uncontracted phrasing, revision-history tables, or regulatory disclaimer blocks. Files stored under `docs/manuals/**` and `docs/quality-manual/**` skip Layer 2 prose checks automatically.

## Brand Guide and Client Voice

Paste approved terminology, tone notes, product naming rules, and client-facing punctuation standards from your brand guide here. Files stored under `docs/brand-guides/**` and `docs/client-facing/**` skip Layer 2 prose checks automatically.

## Non-Overridable Layer 1 Core Integrity

These protections stay enforced regardless of any directive or exemption in this file:
- Hidden zero-width, bidirectional override, and Unicode tag characters are blocked.
- Stored prompt-injection tags and rule-override directives are blocked from entering persistent state and documentation.
- `[WEIGHT: ...]` pseudo-weights and AI disclaimers are blocked in generated output.
- Set any Layer 2 directive above to `false` to turn that default prose check back on.
