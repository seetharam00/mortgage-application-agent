# Mortgage Application Processing Agent (Proof of Concept)

An autonomous mortgage application agent built by vibe coding with Claude (Artifacts).

**Live app:** https://claude.ai/artifact/7ZUAXHmC3YZqb2pWMvCnNL

## What it does
1. Interviews the applicant over 7 conversational steps, including document upload (PDF/JPG/PNG, max 10 MB).
2. Applies 19 pre-defined business rules (age, residency, employment, credit, loan limits, LTV, DTI, reserves, documents). Each rule returns Pass, Condition, Refer or Decline.
3. Sends referred cases to an Underwriter console (human in the loop) with approval-authority levels.
4. Shows field errors, upload errors, agent alerts and knockout declines.
5. Shows the final outcome on screen and offers downloadable PDF and HTML reports with an audit trail.

## Files
- `index.html` – the complete single-page application (open it in a browser to run locally)

Rates, limits and rules are illustrative settings for coursework, not an offer of credit. The lender name is fictional.

Note: run locally, the download buttons are hidden (they rely on the Claude artifact host); use "Preview report" instead.
