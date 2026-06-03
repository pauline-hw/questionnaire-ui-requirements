# Investigation: H-1B Questionnaire — I-129 Gaps & Export

**Source:** Backlog item submitted by Alyssa (B2B), 2026-06-03. DRI per Arthur Mor: Pauline Herbert-Whiting.
**Repo context:** `questionnaire-ui-requirements` is a requirements/spec repo for the Manifest Questionnaire UI. The actual H-1B questionnaire content lives elsewhere (likely the Manifest Questionnaire UI app + a canonical-fields service). This document captures findings, validates the proposal against the current Form I-129, and lays out recommended scope before implementation.

---

## 1. Summary of the reported problem

Attorneys and ops are repeatedly going back to employers on H-1B cases to fill in information the questionnaire doesn't capture. There are two distinct issues:

1. **Content gaps / errors** in the H-1B questionnaire vs. what Form I-129 actually requires:
   - The "H-1B dependency" question is modeled incorrectly.
   - "Years of experience required for the position" is missing.
   - "Minimum education required for the position" is missing.
2. **No export.** The completed questionnaire can't be saved/shared as a document (Word or PDF).

A PDF from Nadia & Lucia with a proposed solution is attached to the original Slack post (not in this repo).

---

## 2. Validation against Form I-129 (Feb 27, 2026 edition, mandatory April 1, 2026)

I cross-checked each claim against the current Form I-129, the H Classification Supplement, the H-1B Data Collection and Filing Fee Exemption Supplement, and the I-129 instructions on uscis.gov.

### 2a. The "dependency" question — **the request is correct, but the underlying concept needs disambiguation**

The proposal describes a two-part test: (1) does the employer have 50+ total US employees, and (2) are more than 50% of them in H-1B / L-1A / L-1B status. **That is unambiguously the Public Law 114-113 ("50/50") fee question, not the H-1B "dependent employer" determination.** These are two different I-129 concepts that often get conflated:

| Concept | Statutory basis | Test | Where it lives on I-129 | Why it matters |
|---|---|---|---|---|
| **H-1B Dependent Employer** | INA § 212(n)(3)(A) | Tiered by FTEs: ≤25 FTEs & >7 H-1Bs; 26–50 FTEs & >12 H-1Bs; 51+ FTEs & H-1Bs ≥ 15% of FTEs | H-1B Data Collection Supplement, Section 1, Item 1.a | Triggers additional LCA attestations (non-displacement, recruitment) for non-exempt H-1B nonimmigrants |
| **Public Law 114-113 fee ("50/50 fee")** | Pub. L. 114-113 (Consolidated Appropriations Act, 2016) | 50+ US employees **AND** >50% in H-1B/L-1A/L-1B status | I-129 main form, fee section (and L Supplement Items 5–6) | Triggers a non-waivable $4,000 (H-1B) / $4,500 (L-1) fee; in effect through Sept 30, 2027 |

The current questionnaire reportedly asks about "50+ employees in H-1B/L status," which is wrong on both counts:

- It's missing the **total US employee** prong of the 50/50 test.
- It collapses two different prongs into one and self-reports a yes/no instead of the underlying counts.

**Implication for the fix:** we need to be explicit about *which* determination we're capturing. Both matter on real H-1B filings. Recommended approach:

- Capture the **underlying counts** (total US FTEs; H-1B headcount; L-1A headcount; L-1B headcount) and let the system **derive** both the dependent-employer status and the 50/50-fee status. This matches Alyssa's note about wanting the percentage "verifiable rather than a self-reported yes/no."
- Surface the derived determinations back to the user with the rule cited, so attorneys can sanity-check.
- Optionally also ask for the self-reported dependent-employer flag and flag mismatches as a QA check.

### 2b. "How many years of experience are required for this position?" — **confirmed missing**

The April 1, 2026 Form I-129 H Classification Supplement, Section 1, **Question 9** asks verbatim: *"How many years of experience are required in order to qualify for this position?"* This is part of the new wage-level-evaluation block (Questions 7–11) USCIS added in the Feb 27, 2026 edition.

### 2c. "Minimum education requirement for the position" — **confirmed missing**

Same supplement, **Question 7**: *"What level of education is required for the position?"*

### 2d. While we're here, three more gaps worth considering

The Feb 2026 I-129 added **five** new questions (7–11), not two. The proposal covers Q7 and Q9. Worth raising with the DRI whether we should also add:

- **Q8 — Field(s) of study that would qualify someone for this position.** Strongly recommended: "specialty occupation" defenses lean heavily on whether the required degree is in a *specific* specialty, and Q8 directly drives that argument. Without it, attorneys will keep going back to employers anyway.
- **Q10 — Special skills required to qualify for the position.**
- **Q11 — How many people the beneficiary will supervise, and their position titles.**

Recommend scoping all five (Q7–Q11) into this work item rather than landing it twice. If we only ship Q7 and Q9, we'll likely re-open this ticket within a quarter once attorneys hit the wage-level questions on a real filing.

### 2e. Export to Word / PDF — **reasonable; PDF is the easy win, Word is the high-value ask**

- **PDF** is straightforward: render the completed questionnaire from the same React tree we already display, either via server-side print (headless Chromium → PDF) or `@react-pdf/renderer`. Lowest risk and quickest to land.
- **Word (.docx)** is the more useful artifact for the legal team because they can edit it before filing. Options: `docx` (Node) or `python-docx` server-side, or `docxtemplater` + a Word template that mirrors the questionnaire layout. The template approach is preferred — it lets legal own the document layout without code changes.
- Either way, the export should be:
  - **Versioned** (include the questionnaire version + completion timestamp in the file header/footer) so we know which I-129 edition the answers map to.
  - **Stable file naming** (e.g. `H1B-Questionnaire_<CaseID>_<Beneficiary>_<YYYY-MM-DD>.{pdf,docx}`).
  - **Audit-logged** at the case level (who exported, when).
  - **Access-controlled** to the case's existing permissions (no new sharing surface).

---

## 3. Recommended scope

Three logical workstreams. They're independent and can ship separately, but #1 should land first because it gates the export's usefulness.

### Workstream 1 — Fix the dependency question (correctness)

- Replace the single self-reported "50+ in H-1B/L" yes/no with structured counts:
  - Total US employees (FTE).
  - Count of US employees in H-1B status.
  - Count of US employees in L-1A status.
  - Count of US employees in L-1B status.
- Derive both:
  - **PL 114-113 50/50 fee applicability** (50+ total **AND** >50% in H-1B/L-1A/L-1B).
  - **H-1B dependent employer status** (tiered test on FTEs + H-1B count).
- Surface the derived values in the UI with a "based on the counts above" explainer + the rule citation.
- Migration: existing answers to the old yes/no should be flagged as "needs re-collection" rather than auto-mapped — the data isn't decomposable.

### Workstream 2 — Add the missing position-requirement questions

Minimum viable: Q7 (education level) + Q9 (years of experience).
Recommended: also Q8 (field of study), Q10 (special skills), Q11 (supervisory). Decision needed from DRI.

For each new field, define:
- Canonical field name + type (e.g. `position.minEducationLevel` enum: None / HS / Associate / Bachelor's / Master's / Doctorate / Professional).
- Validation (Q9 must be ≥0 integer; if Q7 is Bachelor's+ and Q9 is 0, surface a soft warning re: Wage Level I/II implications — see the Reddy Neumann wage-level guidance).
- Mapping to the I-129 PDF / online filing fields so the export populates them directly.

### Workstream 3 — Export completed questionnaire

- **Phase 1: PDF.** Single "Export" button on the completed questionnaire; renders from the same data model used to display answers; auto-includes case metadata header and questionnaire-version footer.
- **Phase 2: Word.** Template-driven (`docxtemplater` style) so legal can iterate on the layout without engineering. Same data model as PDF.
- Telemetry: log exports per case + per user; this is also useful product signal for how often legal actually reaches for it.

---

## 4. Open questions for the DRI (Pauline)

1. Do we expand workstream 2 to all of Q7–Q11, or stay strict to the Slack ask (Q7, Q9 only)?
2. For the dependency question: do we also want a separate explicit prompt for **H-1B dependent employer** status (since the LCA implications are different from the 50/50 fee)? Or is deriving it from the counts sufficient?
3. Export priority order — PDF first then Word, or both together? (Recommend PDF first; Word in a follow-up.)
4. Do we need to migrate existing in-flight H-1B questionnaires that already answered the old dependency question, or is "flag and re-collect" acceptable?
5. Where should the canonical-field changes land — is there a separate canonical-fields repo/service that owns the schema, or do those changes co-locate with the questionnaire UI?

---

## 5. Risks / things to watch

- **Federal-filing accuracy.** The dependency question is currently producing potentially inaccurate determinations on a federal form. This should be treated as a correctness bug, not just a UX nit — recommend prioritizing workstream 1 ahead of the export work.
- **I-129 edition drift.** USCIS rev'd I-129 effective April 1, 2026, and the new wage-level questions are part of that edition. Whatever we ship should record which I-129 edition the answers were collected against, so future edition changes don't silently invalidate stored answers.
- **Self-reported counts.** Employers sometimes guess on H-1B/L counts. Consider a "we'll verify against your I-9 records" hint and/or asking for an as-of date.
- **Word export complexity.** If the team has never shipped .docx generation before, scope a small spike before committing to a deadline.

---

## 6. References

- USCIS Form I-129 (Feb 27, 2026 edition) — H Classification Supplement, Section 1, Q7–Q11.
- USCIS Form I-129 Instructions — H-1B Data Collection and Filing Fee Exemption Supplement, Item 1.a (H-1B dependent employer definition).
- Public Law 114-113 fee guidance: USCIS "H and L Filing Fees for Form I-129" and "Fee Increase for Certain H-1B and L-1 Petitions (Public Law 114-113)."
- Reddy Neumann Brown PC, "New Form I-129 Wage Level Questions: What H-1B Employers Must Know Before April 1, 2026" — wage-level mapping for Q7/Q9 answers.
