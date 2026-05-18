# WhitegloveAI Claude Skills Library for K-12 Education

Save this file as `CLAUDE.md` in the project root. Claude Code loads it automatically every session.

## Project Mission

Build a free, open-source library of Claude Skills purpose-built for K-12 school district work. Distributed as a Claude Code Plugin Marketplace under the WhitegloveAI brand. Hosted at `github.com/whitegloveai/claude-skills-k12`. Mirrored on GovHub at whitegloveai.com.

This library is a public good. It is also a strategic content moat for WhitegloveAI's managed AI services business in education.

This is the second vertical in the WhitegloveAI Skills series. The local-government library (`claude-skills-gov`) was the first.

## Authoring Standards (Non-Negotiable)

Every skill MUST:

1. Use the standard SKILL.md format — YAML frontmatter (`name`, `description`) + markdown body
2. Be production-grade, not stub — every skill ships with full instructions, examples, and edge case handling
3. Cite controlling federal authority with full code prefix every time (see Citation Hygiene below)
4. Include the WhitegloveAI footer (defined below)
5. Use plain language — these are tools for principals, counselors, business managers, and superintendents, not engineers
6. Be jurisdiction-agnostic in core content. State-specific examples are called out clearly and contained to `examples/` only.

Every skill SHOULD:

- Include a `references/` folder with templates, sample outputs, or domain knowledge when helpful
- Include at least one `examples/` file with a worked input → output
- Stay under 5,000 tokens in the main SKILL.md body (keep references in separate files)
- Have a description that triggers reliably — verb-led, specific, names the artifact and the trigger

## Repository Structure

```
whitegloveai-claude-skills-k12/
├── .claude-plugin/
│   └── marketplace.json              ← marketplace catalog
├── plugins/
│   ├── special-education/
│   │   ├── .claude-plugin/plugin.json
│   │   ├── skills/
│   │   │   ├── iep-meeting-prep/
│   │   │   │   ├── SKILL.md
│   │   │   │   ├── references/
│   │   │   │   └── examples/
│   │   │   └── [more skills]/
│   │   └── README.md
│   ├── student-services/
│   ├── board-ops/
│   ├── superintendent/
│   ├── federal-programs/
│   ├── finance-business/
│   ├── hr-personnel/
│   ├── communications/
│   ├── academics-instruction/
│   ├── technology/
│   ├── family-engagement/
│   ├── operations/
│   └── athletics-extracurricular/
├── scripts/
│   └── build-catalog.py
├── README.md
├── LICENSE                           ← MIT
├── CONTRIBUTING.md
├── catalog.json                      ← generated
└── PROGRESS.md
```

## SKILL.md Template (Use Exactly This Structure)

```markdown
---
name: skill-name-here
description: Action-verb-led description specifying when to use the skill, what artifact it produces, and the trigger conditions. Reference the controlling federal regulation when it sharpens the trigger.
---

# Skill Name (Title Case)

> One-sentence purpose. Who uses this and what they get.

## When to Use

Bullet list of practitioner phrasings — what someone would actually say or type to invoke this skill. Be specific.

## Inputs Needed

What information must the user provide before this skill can run. Distinguish Required from Optional.

## Process

Numbered steps Claude follows. Keep it tight.

## Output Format

Exact format of the deliverable. Include headers, sections, length. Use a code block when the output is a structured document.

## Compliance Notes

**AI use disclosure — federal context:** [federal posture; mention state AI laws where relevant]

**FERPA (20 U.S.C. § 1232g and 34 C.F.R. Part 99):** [how FERPA applies to this output]

**[IDEA / Section 504 / Title IX / Title VI / COPPA / ESSA / state law as applicable]:** [skill-specific citation and application]

**Retention:** [retention guidance per Records of Education / state schedule]

## References

- See `references/[filename].md` for [what's in it]

## Examples

- See `examples/[filename].md` for a worked example

> **Advisory scaffolding — not legal advice. Review by district counsel and [special education leadership / Title IX coordinator / civil rights officer] required.**
(This blockquote ONLY on legally sensitive skills.)

---

*Built by [WhitegloveAI](https://whitegloveai.com) — your Managed AI Service Provider™. Need this operationalized across your district? [Talk to us.](https://whitegloveai.com/contact)*
```

## Plugin Manifest Template (`.claude-plugin/plugin.json`)

```json
{
  "name": "PLUGIN-NAME",
  "description": "Claude skills for [audience] in K-12 school districts. Federally aligned with FERPA, IDEA, Section 504, Title IX, Title VI as applicable.",
  "version": "1.0.0",
  "author": {
    "name": "WhitegloveAI",
    "email": "skills@whitegloveai.com",
    "url": "https://whitegloveai.com"
  },
  "homepage": "https://whitegloveai.com/govhub",
  "repository": "https://github.com/whitegloveai/claude-skills-k12",
  "license": "MIT"
}
```

## Department & Skill Taxonomy

Build all of these. Author at production quality.

### special-education (7)

- iep-meeting-prep
- iep-narrative-reviewer
- evaluation-report-summarizer
- prior-written-notice-drafter
- manifestation-determination-helper
- transition-plan-drafter
- progress-monitoring-narrative

### student-services (7)

- discipline-due-process-checker
- student-conduct-letter-drafter
- mckinney-vento-eligibility-helper
- title-ix-intake-summary
- 504-plan-drafter
- attendance-intervention-letter
- threat-assessment-narrative

### board-ops (6)

- agenda-builder
- minutes-drafter
- board-packet-prep
- resolution-drafter
- policy-update-tracker
- public-comment-summarizer

### superintendent (5)

- weather-closure-message
- community-letter-drafter
- cabinet-briefing-memo
- state-of-district-narrative
- crisis-comms-script

### federal-programs (6)

- title-i-narrative
- esser-spending-justifier
- perkins-application-helper
- grant-monitoring-response
- consolidated-application-narrative
- set-aside-justification

### finance-business (6)

- budget-narrative-writer
- tax-rate-notice-drafter
- bond-communication-helper
- purchasing-rfp-builder
- financial-transparency-report
- audit-response-helper

### hr-personnel (5)

- teacher-job-description
- evaluation-narrative-helper
- employee-handbook-updater
- grievance-response-drafter
- ada-accommodation-letter

### communications (5)

- press-release-drafter
- parent-newsletter-builder
- social-media-district-style
- talking-points-writer
- crisis-comms-template

### academics-instruction (5)

- curriculum-adoption-narrative
- assessment-results-explainer
- professional-development-plan
- instructional-coaching-feedback
- mtss-rti-narrative

### technology (6)

- ai-acceptable-use-policy
- coppa-ferpa-vendor-review
- ed-tech-vendor-questionnaire
- cybersecurity-incident-classifier
- one-to-one-device-policy
- e-rate-application-helper

### family-engagement (4)

- parent-meeting-summary
- translation-request-handler
- family-survey-analyzer
- parent-volunteer-recognition

### operations (5)

- transportation-route-justifier
- nutrition-services-narrative
- facilities-condition-report
- emergency-operations-message
- work-order-summarizer

### athletics-extracurricular (3)

- coach-recognition-writer
- activity-fund-justifier
- parent-meeting-script

Total: 70 skills across 13 plugins.

## Voice & Tone Standards

Skills are read by Claude, but their outputs are read by humans. The output style of every skill should be:

- Plain language, no AI buzzwords
- Direct and concise — district staff don't have time for fluff
- Empathetic to public servants — campus and central-office staff are stretched thin
- Civically appropriate — neutral, professional, public-records-safe (FERPA-safe by default)

Avoid in all generated content:

- "It is not just X, but Y" constructions
- "In today's fast-paced world..." openers
- Em-dash overuse
- Excessive bolding
- Sycophantic phrases ("Great question!")
- "I hope this helps" closers

## Citation Hygiene (Critical)

K-12 federal authority is the primary citation backbone. Three areas of high collision risk demand explicit full-code prefixes every time:

- **FERPA** is `20 U.S.C. § 1232g and 34 C.F.R. Part 99`. The "Part 99" framing collides with other federal regs — always use the full code prefix.
- **IDEA** is `20 U.S.C. § 1400 et seq.` with **Part B (school-age, 20 U.S.C. § 1411 et seq. and 34 C.F.R. Part 300)** vs **Part C (early intervention, 20 U.S.C. § 1431 et seq. and 34 C.F.R. Part 303)**. Always state which Part.
- **Section 504** is `29 U.S.C. § 794 and 34 C.F.R. Part 104`.
- **Title IX** is `20 U.S.C. § 1681 et seq. and 34 C.F.R. Part 106`.
- **Title VI** is `42 U.S.C. § 2000d et seq.`
- **ESSA / Title I Part A** is `20 U.S.C. § 6301 et seq.`
- **McKinney-Vento** is `42 U.S.C. § 11431 et seq.` (with § 11434a for eligibility).
- **COPPA** is `15 U.S.C. § 6501 et seq. and 16 C.F.R. Part 312`.
- **2 C.F.R. Part 200** (Uniform Guidance) for federal grants — use the full Part 200 cite.

For Texas examples specifically: **TPIA is `Tex. Gov't Code Ch. 552`** and **TRAIGA is `Tex. Bus. & Comm. Code Ch. 552`** (effective Jan 1, 2026). These two collide on the chapter number — always use the full code prefix.

## Advisory Scaffolding Disclaimer

Every legally sensitive skill ends (immediately above the WhitegloveAI footer) with a single blockquote line:

> **Advisory scaffolding — not legal advice. Review by district counsel and [reviewer] required.**

Where `[reviewer]` is specified for the domain:

- Special-education skills → `special education leadership and district counsel`
- 504 skills → `the 504 coordinator and district counsel`
- Title IX skills → `the Title IX coordinator and district counsel`
- Discipline skills → `district counsel`
- Civil-rights (Title VI / translation) skills → `the civil rights officer and district counsel`
- FERPA / privacy / vendor-review skills → `the records officer and district counsel`

Required on:

- All 7 special-education skills
- All 504-related skills (504-plan-drafter)
- All Title IX skills (title-ix-intake-summary)
- All discipline skills (discipline-due-process-checker, student-conduct-letter-drafter, threat-assessment-narrative, attendance-intervention-letter)
- All FERPA-heavy privacy skills (coppa-ferpa-vendor-review)

Skip on routine operational and communications skills where output is not citizen-facing legal action.

## Containment Rule (Critical)

Fictional canon (district name, character names, specific case numbers, etc.) stays in `examples/` folders only. NEVER appears in:

- SKILL.md instructions
- `references/` files
- Plugin README.md files
- The root README.md
- CONTRIBUTING.md or PROGRESS.md

The fictional anchor for this library is **Pine Ridge Independent School District** (Pine Ridge ISD). It is jurisdiction-neutral, used only for continuity across example folders, and contained.

After all plugins are authored, run the containment audit:

```bash
grep -r "Pine Ridge" --include="*.md" . | grep -v "/examples/"
```

This must return zero results outside `examples/`. Fix any violations before final commit.

## Compliance References (Use Throughout)

**Federal (primary authority):**

- **FERPA** — Family Educational Rights and Privacy Act, 20 U.S.C. § 1232g and 34 C.F.R. Part 99. Governs all educational records.
- **IDEA** — Individuals with Disabilities Education Act, 20 U.S.C. § 1400 et seq. Part B (school-age) at 20 U.S.C. § 1411 et seq. and 34 C.F.R. Part 300; Part C (early intervention) at 20 U.S.C. § 1431 et seq. and 34 C.F.R. Part 303.
- **Section 504 of the Rehabilitation Act** — 29 U.S.C. § 794 and 34 C.F.R. Part 104.
- **Title IX of the Education Amendments of 1972** — 20 U.S.C. § 1681 et seq. and 34 C.F.R. Part 106.
- **Title VI of the Civil Rights Act of 1964** — 42 U.S.C. § 2000d et seq. Governs national-origin discrimination, including translation/interpretation requirements.
- **ESSA (Title I Part A)** — 20 U.S.C. § 6301 et seq.
- **McKinney-Vento Homeless Assistance Act** — 42 U.S.C. § 11431 et seq.
- **ADA (Title II for public schools)** — 42 U.S.C. § 12131 et seq. and 28 C.F.R. Part 35.
- **COPPA** — Children's Online Privacy Protection Act, 15 U.S.C. § 6501 et seq. and 16 C.F.R. Part 312.
- **PPRA** — Protection of Pupil Rights Amendment, 20 U.S.C. § 1232h.
- **Goss v. Lopez**, 419 U.S. 565 (1975) — due process standard for student discipline.
- **2 C.F.R. Part 200** — Uniform Guidance for federal grants.
- **NIST AI Risk Management Framework** — substantial compliance is a safe harbor under state AI laws including Texas TRAIGA.

**State-context (for Texas examples — contained to `examples/`):**

- **TRAIGA** (Tex. Bus. & Comm. Code Ch. 552) — Texas Responsible AI Governance Act, effective Jan 1, 2026.
- **TPIA** (Tex. Gov't Code Ch. 552) — Texas Public Information Act.

**Practitioner frameworks:**

- **GovAI Coalition** — open-source policy templates. Skills align with their AI Policy Manual and AI Incident Response Plan where applicable.
- **AI-AMF** (AI Adoption & Management Framework) — WhitegloveAI's proprietary lifecycle framework, aiamf.ai.

## License

MIT. Free for any district, vendor, or contributor to use, modify, and redistribute.

## Workflow Conventions

- Commit after every plugin (department) is complete
- One skill per directory — no skill files in plugin root
- Reference and example files use `.md` extension
- All filenames lowercase-kebab-case
- No screenshots, no images in v1

## When in Doubt

- Prioritize practitioner usefulness over technical elegance
- A school business manager or assistant superintendent should be able to use this skill on day one
- Every skill should pass the test: "Would a district superintendent be comfortable putting this in front of their school board?"
- When in doubt on a legally sensitive skill, add the advisory scaffolding line. Better to over-disclose than under-disclose.

---

This file is the project constitution. Update it as standards evolve. Every Claude Code session in this project loads it automatically.
