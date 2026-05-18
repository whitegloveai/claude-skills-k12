# Contributing

This library is a public good for K-12 district practitioners. Contributions from district staff, vendors, and education-technology civic technologists are welcome.

## Before you start

Read [CLAUDE.md](CLAUDE.md). It is the project constitution and defines authoring standards, voice, and compliance posture. Every PR is reviewed against it.

## What we accept

**Yes:**

- New skills that fit one of the 13 existing department plugins
- Improvements to existing skills (better examples, sharper descriptions, more accurate compliance language)
- New reference files inside an existing skill's `references/` folder
- New worked examples inside an existing skill's `examples/` folder
- Fixes to outdated federal or state statutory citations

**Ask first** (open an issue before opening a PR):

- New department plugins
- Changes to the SKILL.md template structure
- Changes to authoring standards in CLAUDE.md

**No:**

- Skills that target a single state's workflow (we keep core skills jurisdiction-agnostic; state-specific touches go in references and examples)
- Skills that require paid integrations or proprietary data sources
- Skills that produce content meant to bypass FERPA, IDEA procedural safeguards, due process, or federal grant requirements
- Skills that put a child's personally identifiable information at risk of disclosure

## Quality bar

Every skill must pass this test: **Would a district superintendent be comfortable putting this in front of their school board?**

That means:

- Plain language. No AI buzzwords, no hype.
- Outputs are FERPA-safe and public-records-safe by default.
- Federal citations are correct, current, and use the full code prefix every time (see Citation Hygiene in CLAUDE.md).
- Legally sensitive skills include the Advisory Scaffolding disclaimer.
- Examples reflect realistic district scenarios, not generic placeholders.

## SKILL.md format

Use the template in [CLAUDE.md](CLAUDE.md#skillmd-template-use-exactly-this-structure) exactly. Required frontmatter:

```yaml
---
name: skill-name-here
description: Action-verb-led description with trigger conditions, artifact, and K-12 context.
---
```

Required sections in the body:

1. One-sentence purpose (italic blockquote)
2. When to Use
3. Inputs Needed
4. Process
5. Output Format
6. Compliance Notes (federal citations with full code prefix)
7. References (links to files in `references/`)
8. Examples (links to files in `examples/`)
9. Advisory scaffolding (legally sensitive skills only)
10. WhitegloveAI footer

Keep the SKILL.md body under 5,000 tokens. Long content goes in `references/`.

## Description writing

The description field is what makes the skill trigger reliably. A weak description leaves a useful skill unused.

**Strong:**

> Drafts a Prior Written Notice (PWN) under 34 C.F.R. § 300.503 documenting a proposed or refused change to a student's IEP, evaluation, identification, or placement. Use when the IEP team has reached a decision that triggers PWN under IDEA Part B and the case manager needs to capture the required content for parents.

**Weak:**

> Helps with IEP paperwork.

Lead with the verb. Name the artifact. Name the trigger context. Cite the controlling federal regulation when it sharpens the trigger.

## Citation hygiene

Three high-collision areas require the full code prefix every time:

- **FERPA** = `20 U.S.C. § 1232g and 34 C.F.R. Part 99`. Never just "Part 99."
- **IDEA Part B** = `20 U.S.C. § 1411 et seq. and 34 C.F.R. Part 300`; **Part C** = `20 U.S.C. § 1431 et seq. and 34 C.F.R. Part 303`. Always specify which Part.
- **TPIA vs TRAIGA** in Texas examples: `Tex. Gov't Code Ch. 552` (TPIA) vs `Tex. Bus. & Comm. Code Ch. 552` (TRAIGA). Always full code prefix.

## Pull request checklist

Before opening a PR:

- [ ] SKILL.md has both required frontmatter fields (`name`, `description`)
- [ ] Description is verb-led, specific, and under 250 characters
- [ ] All required body sections are present
- [ ] At least one example in `examples/` (input → output)
- [ ] Federal citations use full code prefix
- [ ] Advisory scaffolding present if the skill is legally sensitive
- [ ] WhitegloveAI footer included
- [ ] Filenames are lowercase-kebab-case
- [ ] No images, no screenshots (v1 standard)
- [ ] Voice and tone match the standards in CLAUDE.md
- [ ] No fictional district / character names outside `examples/`

## How review works

A maintainer will review for:

1. **Triggering** — does the description match real practitioner phrasings?
2. **Output quality** — would a special-ed director, principal, or business manager sign this?
3. **Compliance** — are the federal citations correct, current, and full-prefixed?
4. **Voice** — plain language, no AI tells
5. **Containment** — no fictional canon outside `examples/`

Expect 1–2 rounds of revision. We will be specific in feedback.

## Licensing

All contributions are MIT licensed. By submitting a PR you agree your contribution can be redistributed under that license.

## Recognition

Contributors are listed in plugin READMEs and the project README. If you are a public servant contributing on personal time, we credit you by name and district. If you are a vendor contributing, we credit your organization.

---

*Maintained by [WhitegloveAI](https://whitegloveai.com). Questions? skills@whitegloveai.com*
