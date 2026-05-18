# student-services

Claude skills for student services in K-12 school districts. Built for school counselors, deans of students, assistant principals, Title IX coordinators, 504 coordinators, McKinney-Vento liaisons, and threat assessment team members. Output here is procedurally precise; due process requires it.

## Skills in this plugin

| Skill | Purpose |
|---|---|
| [discipline-due-process-checker](skills/discipline-due-process-checker) | Checks a proposed suspension or expulsion against Goss v. Lopez (419 U.S. 565) and district code of conduct due process |
| [student-conduct-letter-drafter](skills/student-conduct-letter-drafter) | Drafts disciplinary action notice to parents with required notice and appeal elements |
| [mckinney-vento-eligibility-helper](skills/mckinney-vento-eligibility-helper) | Walks an enrollment scenario through 42 U.S.C. § 11434a McKinney-Vento eligibility |
| [title-ix-intake-summary](skills/title-ix-intake-summary) | Drafts an intake summary for the Title IX coordinator under 34 C.F.R. Part 106 |
| [504-plan-drafter](skills/504-plan-drafter) | Drafts a Section 504 accommodation plan under 34 C.F.R. Part 104 |
| [attendance-intervention-letter](skills/attendance-intervention-letter) | Drafts the appropriate-tier attendance/truancy intervention letter to families |
| [threat-assessment-narrative](skills/threat-assessment-narrative) | Drafts threat assessment team documentation with risk-level rationale and intervention plan |

## Install

```
/plugin install student-services@whitegloveai-k12
```

## Compliance and disclaimer

Output from these skills is **not legal advice** and is not a substitute for the judgment of district counsel, the Title IX coordinator, the 504 coordinator, or licensed mental health professionals. The skills are drafting aids. Constitutional due process under Goss v. Lopez, Title IX (20 U.S.C. § 1681 et seq.), Section 504 (29 U.S.C. § 794), McKinney-Vento (42 U.S.C. § 11431 et seq.), and FERPA (20 U.S.C. § 1232g) apply throughout. Anything generated should be reviewed by the appropriate coordinator and district counsel before action is taken or letters are sent.

## Notes on Examples

Examples in this plugin reference the fictional Pine Ridge Independent School District for continuity across skills. The skill logic is jurisdiction-agnostic — adapt example specifics to your district.

## License

[MIT](../../LICENSE).

---

*Built by [WhitegloveAI](https://whitegloveai.com) — your Managed AI Service Provider™.*
