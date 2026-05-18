# Progress Tracker

Build status. Updated as plugins and skills move through scaffold → authored → reviewed.

## v1.1.0 — Special-Education Expansion (current)

Extends the special-education plugin from 7 to 15 skills and bumps the library total from 70 to 78 skills across 13 plugins. Special-education plugin moves to `v1.1.0`.

**Scope of the change.** Authored 10 new SKILL.md files inside `plugins/special-education/skills/` and 10 paired worked examples. Two of the 10 new skills replace earlier-versioned counterparts; the obsolete skills were removed before the new ones were authored:

- `iep-progress-report-drafter` (new) replaces `progress-monitoring-narrative` (removed)
- `transition-plan-helper` (new) replaces `transition-plan-drafter` (removed)

The other 8 are net-new to the library:

- `iep-amendment-form` — without-meeting amendment under 34 C.F.R. § 300.324(a)(4); flags when a meeting under § 300.324(a)(3) is required instead.
- `procedural-safeguards-cover-letter` — accompanies delivery of the safeguards notice under 34 C.F.R. § 300.504.
- `functional-behavior-assessment-summary` — FBA summary report aligned to 34 C.F.R. § 300.530(f) and positive behavior support practice.
- `behavior-intervention-plan-helper` — BIP development following an FBA, aligned to the IEP team obligation at 34 C.F.R. § 300.324(a)(2)(i).
- `lre-determination-helper` — IEP team LRE placement analysis under 34 C.F.R. §§ 300.114–117 with circuit-specific test references (Daniel R.R., Roncker, Holland, Hartmann).
- `esy-eligibility-helper` — ESY eligibility analysis under 34 C.F.R. § 300.106 with multi-factor framework references.
- `independent-educational-evaluation-response` — LEA response to a parent IEE request under 34 C.F.R. § 300.502. Heavy litigation exposure; district counsel review required.
- `dispute-resolution-response` — initial intake summary for mediation, due-process, and state-complaint filings under 34 C.F.R. §§ 300.151–153, 300.506, and 300.508.

**Standards verification at v1.1.0 wrap.**

- All 15 special-education SKILL.md files present ✓
- All 15 worked examples present ✓
- Advisory scaffolding disclaimer on 15 of 15 SKILL.md ✓
- Federal citation hygiene — full code prefix on every authority cited ✓
- Containment audit clean — Pine Ridge ISD held to `examples/` plus the `## Examples` bullet pointer at the bottom of each SKILL.md (matches the convention set in v1.0.0). One stray "Pine Ridge ISD" was found inside the Output Format template of the IEE-response SKILL.md and replaced with `[LEA name]` placeholder before commit.
- WhitegloveAI footer on every SKILL.md ✓
- `plugins/special-education/.claude-plugin/plugin.json` bumped to `1.1.0` ✓
- `plugins/special-education/README.md` updated to list the 15 skills ✓
- `catalog.json` regenerated — `plugin_count: 13`, `skill_count: 78` ✓

**Cross-skill threads added in v1.1.0 examples.**

- The `functional-behavior-assessment-summary` example and the `behavior-intervention-plan-helper` example anchor to the same fictional 7th-grade student (Westbridge MS) with documented elopement behavior — the FBA's hypothesized function flows directly into the BIP's replacement-behavior teaching and reinforcement plan.
- The `independent-educational-evaluation-response` example threads the LEA's response to a parent disagreeing with the same March 2026 fictional FIE referenced in the v1.0.0 `evaluation-report-summarizer` example, demonstrating the IEE flow downstream of an LEA evaluation.

---

## v1 Reconciliation

## Status legend

- 🟦 scaffolded — directory exists
- 🟨 authored — SKILL.md complete, examples drafted
- 🟩 reviewed — passed maintainer review, ready to ship

## v1 Reconciliation

Library target: **70 skills across 13 plugins**. Final count: 70 authored, 70 worked examples, 17 reference files.

## Plugins — all 70 skills authored

### special-education (7/7) — Phase 1

- 🟨 iep-meeting-prep (+ 1 ref: required-attendees-by-meeting-type)
- 🟨 iep-narrative-reviewer
- 🟨 evaluation-report-summarizer
- 🟨 prior-written-notice-drafter (+ 1 ref: pwn-content-checklist)
- 🟨 manifestation-determination-helper
- 🟨 transition-plan-drafter
- 🟨 progress-monitoring-narrative

**Every special-education SKILL.md and every example carries the explicit "Advisory scaffolding — not legal advice. Review by special education leadership and district counsel required." disclaimer line above the WhitegloveAI footer.**

### student-services (7/7) — Phase 2

- 🟨 discipline-due-process-checker (+ 1 ref: goss-three-step-checklist)
- 🟨 student-conduct-letter-drafter (+ 1 ref: required-letter-elements-checklist)
- 🟨 mckinney-vento-eligibility-helper (+ 1 ref: mv-definition-sub-categories)
- 🟨 title-ix-intake-summary (+ 1 ref: supportive-measures-menu)
- 🟨 504-plan-drafter (+ 1 ref: major-life-activities-checklist)
- 🟨 attendance-intervention-letter (+ 1 ref: tier-1-2-3-thresholds)
- 🟨 threat-assessment-narrative (+ 1 ref: risk-level-rationale-stems)

**Every student-services SKILL.md carries the advisory scaffolding disclaimer with the appropriate reviewer (district counsel, Title IX coordinator, 504 coordinator, McKinney-Vento liaison, or civil rights officer per skill).**

### board-ops (6/6) — Phase 3

- 🟨 agenda-builder
- 🟨 minutes-drafter
- 🟨 board-packet-prep
- 🟨 resolution-drafter
- 🟨 policy-update-tracker
- 🟨 public-comment-summarizer

Cross-skill thread: a single fictional May 18 Pine Ridge ISD regular board meeting flows through agenda-builder → minutes-drafter → board-packet-prep → resolution-drafter.

### superintendent (5/5) — Phase 4

- 🟨 weather-closure-message
- 🟨 community-letter-drafter
- 🟨 cabinet-briefing-memo
- 🟨 state-of-district-narrative
- 🟨 crisis-comms-script

### federal-programs (6/6) — Phase 5

- 🟨 title-i-narrative (+ 2 refs: title-i-narrative-outline, lea-plan-content-checklist)
- 🟨 esser-spending-justifier (+ 2 refs: esser-allowability-matrix, uniform-guidance-cost-principles-summary)
- 🟨 perkins-application-helper (+ 1 ref: perkins-v-clna-checklist)
- 🟨 grant-monitoring-response
- 🟨 consolidated-application-narrative
- 🟨 set-aside-justification

Audit-grade citation discipline throughout. ESSER I (CARES Act, Pub. L. 116-136), ESSER II (CRRSA, Pub. L. 116-260), and ESSER III (ARP, Pub. L. 117-2) named and cited distinctly. 2 C.F.R. Part 200 cost principles and § 200.334 retention cited at every allowability and recordkeeping junction.

### finance-business (6/6) — Phase 6

- 🟨 budget-narrative-writer
- 🟨 tax-rate-notice-drafter
- 🟨 bond-communication-helper
- 🟨 purchasing-rfp-builder
- 🟨 financial-transparency-report
- 🟨 audit-response-helper

### hr-personnel (5/5) — Phase 7

- 🟨 teacher-job-description
- 🟨 evaluation-narrative-helper
- 🟨 employee-handbook-updater
- 🟨 grievance-response-drafter
- 🟨 ada-accommodation-letter (advisory scaffolding present; reviewer: district counsel)

### communications (5/5) — Phase 8

- 🟨 press-release-drafter
- 🟨 parent-newsletter-builder
- 🟨 social-media-district-style
- 🟨 talking-points-writer
- 🟨 crisis-comms-template

### academics-instruction (5/5) — Phase 9

- 🟨 curriculum-adoption-narrative
- 🟨 assessment-results-explainer
- 🟨 professional-development-plan
- 🟨 instructional-coaching-feedback
- 🟨 mtss-rti-narrative

### technology (6/6) — Phase 10

- 🟨 ai-acceptable-use-policy (+ 2 refs: coppa-ferpa-crosswalk, nist-ai-rmf-k12-mapping)
- 🟨 coppa-ferpa-vendor-review (advisory scaffolding present; reviewer: data privacy officer / records officer and district counsel; + 1 ref: vendor-review-decision-tree)
- 🟨 ed-tech-vendor-questionnaire
- 🟨 cybersecurity-incident-classifier
- 🟨 one-to-one-device-policy
- 🟨 e-rate-application-helper

NIST AI RMF (NIST AI 100-1) Govern / Map / Measure / Manage anchored in the AI AUP. CIPA (47 U.S.C. § 254(h)(5)) certification cited in E-Rate.

### family-engagement (4/4) — Phase 11

- 🟨 parent-meeting-summary
- 🟨 translation-request-handler (advisory scaffolding present; reviewer: civil rights officer and district counsel)
- 🟨 family-survey-analyzer
- 🟨 parent-volunteer-recognition

### operations (5/5) — Phase 12

- 🟨 transportation-route-justifier
- 🟨 nutrition-services-narrative
- 🟨 facilities-condition-report
- 🟨 emergency-operations-message
- 🟨 work-order-summarizer

### athletics-extracurricular (3/3) — Phase 13

- 🟨 coach-recognition-writer
- 🟨 activity-fund-justifier
- 🟨 parent-meeting-script

## Totals

- **Plugins:** 13 / 13
- **Skills scaffolded:** 70 / 70
- **Skills authored:** 70 / 70 ✓
- **Worked examples:** 70 (one per skill)
- **Reference files:** 17
- **Skills reviewed:** 0 / 70 (pending maintainer review)

## Final verification (run at wrap)

- **SKILL.md files:** 70 / 70 ✓
- **Worked examples:** 70 (one per skill) ✓
- **Reference files:** 17 ✓
- **Citation hygiene:** Every cited federal authority uses full code prefix. FERPA cited as `20 U.S.C. § 1232g and 34 C.F.R. Part 99` throughout; IDEA Part B as `20 U.S.C. § 1411 et seq. and 34 C.F.R. Part 300`; Section 504 as `29 U.S.C. § 794 and 34 C.F.R. Part 104`; Title IX as `20 U.S.C. § 1681 et seq. and 34 C.F.R. Part 106`; Title VI as `42 U.S.C. § 2000d et seq.`; McKinney-Vento as `42 U.S.C. § 11431 et seq.` with `§ 11434a` for eligibility; ADA Title II as `42 U.S.C. § 12131 et seq. and 28 C.F.R. Part 35`; COPPA as `15 U.S.C. § 6501 et seq. and 16 C.F.R. Part 312`; PPRA as `20 U.S.C. § 1232h`; ESSA as `20 U.S.C. § 6301 et seq.`; Perkins V as `20 U.S.C. § 2301 et seq.`; Uniform Guidance as `2 C.F.R. Part 200`. Bare "Part 99" / "Part 300" / "Part 106" without full prefix appear only as line-wrap continuations of fully-prefixed citations — verified by inspection. ✓
- **Texas-state citations contained:** TPIA (`Tex. Gov't Code Ch. 552`) vs TRAIGA (`Tex. Bus. & Comm. Code Ch. 552`) distinguished in examples; Texas Truth-in-Taxation (`Tex. Tax Code § 26.04` and `§ 26.05`), Texas concussion statute (`Tex. Educ. Code §§ 38.151–38.160`), UIL eligibility (`Tex. Educ. Code § 33.081`), and Texas attendance (`Tex. Educ. Code § 25.0915`) appear only in example files. SKILL.md bodies are jurisdiction-agnostic. ✓
- **Advisory scaffolding:** present on all 17 expected SKILL.md files (all 7 special-education, all 7 student-services, hr-personnel/ada-accommodation-letter, family-engagement/translation-request-handler, technology/coppa-ferpa-vendor-review). Absent from the other 53 skills, as designed. ✓
- **WhitegloveAI footer:** present in all 70 SKILL.md files. ✓
- **Fictional-canon containment:** Pine Ridge Independent School District (and the campuses Aurora Heights Elementary, Westbridge Middle School, North Park High School) and all fictional character names appear only inside `examples/` folders. The remaining root-level mentions are:
  - the root README.md "About the Examples" disclosure paragraph,
  - the CLAUDE.md "Containment Rule" section (which defines Pine Ridge ISD as the official fictional anchor),
  - each plugin README's "Notes on Examples" disclosure (mirrors the gov library's Cedar Ridge convention), and
  - the single `## Examples` bullet at the bottom of each SKILL.md pointing to its worked example (matches the special-education prior-written-notice-drafter exemplar pattern set in Phase 1).
  These are intentional and they match the gov library's containment convention exactly. One containment violation found and fixed: a stray "Pine Ridge ISD" inside the Output Format template of `hr-personnel/ada-accommodation-letter/SKILL.md` was replaced with the `[District name]` placeholder. ✓
- **Catalog generation:** `python3 scripts/build-catalog.py` writes `catalog.json` with `plugin_count: 13`, `skill_count: 70`. ✓

## Build approach

- Phase 1 (special-education) authored directly by the project lead — establishes the advisory-scaffolding pattern, the federal citation discipline, and the SKILL.md voice.
- Phases 2–13 authored by 12 parallel subagents (one per plugin), each briefed with the K-12 CLAUDE.md as required reading and the special-education `prior-written-notice-drafter` SKILL.md as the gold-standard exemplar to match.
- Per-phase commit cadence preserved the gov library convention.

## Commits

- `08492fb` Repo scaffold + marketplace catalog
- `7b8c98d` Phase 1 complete — 7 skills across special-education
- `8665131` Phases 3, 4, 7, 8, 11, 13 complete — 28 skills across board-ops, superintendent, hr-personnel, communications, family-engagement, athletics-extracurricular
- `a4405bb` Phases 2, 5, 6, 9, 10, 12 complete — 35 skills + containment fix
- *(next commit, pending)* catalog.json + PROGRESS.md — wrap

## Cross-skill threads in the worked examples

The example folders anchor to a single fictional Pine Ridge ISD (and the three campuses Aurora Heights Elementary, Westbridge Middle School, North Park High School) used consistently across plugins. Notable multi-skill threads:

- A regular Pine Ridge ISD May 18 board meeting flows through `board-ops/agenda-builder` → `minutes-drafter` → `board-packet-prep` → `resolution-drafter`.
- A campus shelter-in-place incident at Westbridge MS appears in both `superintendent/crisis-comms-script` and `communications/crisis-comms-template`, written from the superintendent and comms-office sides respectively.
- A struggling 4th-grade reader appears in `academics-instruction/mtss-rti-narrative` (Tier 2 → Tier 3) and `special-education/evaluation-report-summarizer` (FIE summary after referral), tracing the MTSS-to-evaluation flow.
- A National Merit announcement in `communications/press-release-drafter` and a state-of-the-district excerpt in `superintendent/state-of-district-narrative` share academic-indicator context.
- The hr-personnel `ada-accommodation-letter` and the operations `facilities-condition-report` both involve facilities maintenance staff at Aurora Heights, allowing cross-plugin staff continuity.

## Known follow-ups / known-but-deferred

1. **Maintainer review pass** — 2–3 skills per plugin spot-checked against the standards. Highest focus on the user's stated targets: every special-education skill (advisory scaffolding verified), every student-services discipline skill (due process language verified), `federal-programs/title-i-narrative` and `esser-spending-justifier` (audit-grade), and `technology/ai-acceptable-use-policy` (NIST AI RMF posture).
2. **Push to GitHub** when the project owner greenlights:
   ```bash
   gh repo create whitegloveai/claude-skills-k12 --public --source=. --remote=origin
   git push -u origin main
   git tag -a v1.0.0 -m "WhitegloveAI Claude Skills for K-12 v1.0.0 — 70 skills across 13 plugins"
   git push origin v1.0.0
   gh release create v1.0.0 --notes-file PROGRESS.md
   ```
3. **GovHub mirror** at whitegloveai.com.
4. **Submit to anthropics/claude-plugins-official** via clau.de/plugin-directory-submission.

## Recommended next iterations (post-v1)

- Add `references/` files to the plugins that currently have none (board-ops, superintendent, finance-business, hr-personnel, communications, academics-instruction, operations, athletics-extracurricular) — selectively, only where domain depth helps practitioners.
- Add a Spanish-language example to one parent-facing skill per plugin (Title VI meaningful-communication signal).
- Add a "v2 — vendor evaluation pack" combining `coppa-ferpa-vendor-review`, `ed-tech-vendor-questionnaire`, and a new `dpa-redline-helper` skill.
- Consider a separate `early-childhood` plugin covering IDEA Part C (early intervention) transition to Part B (school-age) — a known boundary case that practitioners hit at age 3.
- Authorize a small `student-information-system` plugin if districts surface that as a need (data-element mapping, FERPA disclosure logs, directory-information notice).
- Consider a sibling Higher Ed library (per the project roadmap).

## Containment-rule note for future maintainers

The library's containment rule (CLAUDE.md, "Containment Rule") restricts substantive fictional canon — specific incidents, characters, case numbers, dates — to `examples/` folders. The rule is **not** absolute against the words "Pine Ridge ISD" appearing in non-example files; the disclosure paragraphs in the root README, in CLAUDE.md, in plugin READMEs, and in the single `## Examples` bullet at the bottom of each SKILL.md are intentional and they mirror the gov library's Cedar Ridge convention. The audit check is therefore semantic, not lexical: fictional canon appearing as substantive content outside `examples/` is a violation; disclosure or example-pointer references are not.
