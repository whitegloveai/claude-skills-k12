# special-education

Claude skills for special education in K-12 school districts. Built for special education directors, case managers, diagnosticians, LSSPs, BCBAs, speech-language pathologists, IEP team members, and the central-office staff who carry the procedural-safeguards weight of IDEA Part B. Output here is paralegal-grade drafting; special education leadership and district counsel review everything before it leaves the office.

## Skills in this plugin

| Skill | Purpose |
|---|---|
| [iep-meeting-prep](skills/iep-meeting-prep) | Drafts agenda, prep notes, and required-attendee list for an IEP team meeting under 34 C.F.R. § 300.321 |
| [iep-narrative-reviewer](skills/iep-narrative-reviewer) | Reviews IEP present-levels, measurable annual goals, and services narrative for legal sufficiency under 34 C.F.R. § 300.320 |
| [evaluation-report-summarizer](skills/evaluation-report-summarizer) | Summarizes a Full Individual Evaluation (FIE) for the IEP team in plain language |
| [prior-written-notice-drafter](skills/prior-written-notice-drafter) | Drafts a Prior Written Notice (PWN) under 34 C.F.R. § 300.503 |
| [iep-amendment-form](skills/iep-amendment-form) | Drafts an IEP amendment using the without-meeting procedure under 34 C.F.R. § 300.324(a)(4); flags when a meeting is required instead |
| [iep-progress-report-drafter](skills/iep-progress-report-drafter) | Drafts the periodic IEP goal progress report required under 34 C.F.R. § 300.320(a)(3) |
| [procedural-safeguards-cover-letter](skills/procedural-safeguards-cover-letter) | Drafts the cover letter accompanying delivery of the Notice of Procedural Safeguards under 34 C.F.R. § 300.504 |
| [manifestation-determination-helper](skills/manifestation-determination-helper) | Structures a manifestation determination review under 34 C.F.R. § 300.530(e) |
| [functional-behavior-assessment-summary](skills/functional-behavior-assessment-summary) | Drafts the FBA summary report supporting BIP development under 34 C.F.R. § 300.530(f) |
| [behavior-intervention-plan-helper](skills/behavior-intervention-plan-helper) | Drafts the BIP following an FBA, aligned to positive behavior support and the IEP team obligation at 34 C.F.R. § 300.324(a)(2)(i) |
| [lre-determination-helper](skills/lre-determination-helper) | Structures the IEP team's Least Restrictive Environment placement analysis under 34 C.F.R. §§ 300.114–117 |
| [esy-eligibility-helper](skills/esy-eligibility-helper) | Structures the IEP team's Extended School Year eligibility analysis under 34 C.F.R. § 300.106 |
| [transition-plan-helper](skills/transition-plan-helper) | Drafts the postsecondary transition section of the IEP required by 34 C.F.R. § 300.320(b) |
| [independent-educational-evaluation-response](skills/independent-educational-evaluation-response) | Drafts the LEA's response to a parent IEE request under 34 C.F.R. § 300.502 |
| [dispute-resolution-response](skills/dispute-resolution-response) | Drafts the initial intake summary for mediation, due-process, or state complaint filings under 34 C.F.R. §§ 300.151–153, 300.506, and 300.508 |

## Install

```
/plugin install special-education@whitegloveai-k12
```

## Compliance and disclaimer

Output from these skills is **not legal advice** and is not a substitute for the judgment of district counsel, special education leadership, or a licensed clinician. The skills are drafting aids for use by qualified special education staff. IDEA Part B (20 U.S.C. § 1411 et seq. and 34 C.F.R. Part 300) and FERPA (20 U.S.C. § 1232g and 34 C.F.R. Part 99) procedural safeguards apply throughout. Anything generated should be reviewed by district counsel and special education leadership before being placed in a student's educational record or sent to parents. Two skills in particular — `independent-educational-evaluation-response` and `dispute-resolution-response` — produce intake-level drafts only; district counsel directs the response.

## Notes on Examples

Examples in this plugin reference the fictional Pine Ridge Independent School District for continuity across skills. The skill logic is jurisdiction-agnostic — adapt example specifics to your district.

## License

[MIT](../../LICENSE).

---

*Built by [WhitegloveAI](https://whitegloveai.com) — your Managed AI Service Provider™.*
