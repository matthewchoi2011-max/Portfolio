# CLAUDE.md — working rules for this repo

This is a portfolio, not a codebase. Every page is evidence for one claim:
"I can take a fuzzy hardware + software problem and make it work reliably."

## Rules
- Write like a datasheet: specs, numbers, test results. No hype words ("cutting-edge", "passionate", "revolutionary").
- Work projects: describe the engineering problem and approach only. No company name beyond "microdisplay semiconductor company", no product names, no raw data, no internal photos unless cleared. Re-plot or normalize data.
- Every case study follows `docs/templates/case-study.md`. Don't add sections; leave TBD instead of inventing numbers.
- Never invent results. If a number is unknown, write `_TBD_`.
- Monthly logs (`log/YYYY-MM.md`) are raw notes; case studies are curated from them.

## Templates
- Case study: `docs/templates/case-study.md`
- Monthly log: `docs/templates/monthly-log.md`
- Decision record: `docs/templates/decision-record.md` → save to `docs/decisions/YYYY-MM-DD_<project>_dr-NNN_<short-title>.md`
- Failure report: `docs/templates/failure-report.md` → save to `docs/failures/YYYY-MM-DD_<project>_fail-NNN_<short-title>.md`
- Phase plan: `docs/templates/phase-plan.md` (used by `docs/roadmap.md`)
