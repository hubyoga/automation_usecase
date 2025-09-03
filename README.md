# Automated 3‑Way Match & AP Invoice-to-Payment Workflow for Mid‑Market B2B Procurement

Reduce invoice cycle time and payment errors by automating capture → 3‑way match → approvals → ERP sync → payment reconciliation.

This repository contains the **final assignment deliverable** for _Identify & Document a Real‑World Automation Use Case_.  
It includes a detailed design document, KPIs, failure modes, security considerations, and a phased rollout plan.

## Repository Contents

- `docs/Automation_Use_Case.md` — Full write‑up with all required sections.
- `docs/sample-data/` — Example payloads and schemas used in the workflow.
- `docs/diagrams/` — Text-based diagrams of the workflow and data model.
- `LICENSE` — MIT License.
- `.gitignore` — Common Python/Node/Docs ignores.

## Quick Preview

- **Problem:** Manual AP processing causes delays, mismatches, and late fees.  
- **Solution:** OCR capture → Vendor validation → **3‑way match** (PO/GRN/Invoice) → Dynamic approvals → ERP sync → Payment run → Reconciliation & vendor notifications.

## How to Use (Upload to GitHub)

1. Download the ZIP from this Chat (below).
2. Extract it.
3. Create a new GitHub repository (empty).
4. In the extracted folder, run:
   ```bash
   git init
   git add .
   git commit -m "Add final automation use case assignment"
   git branch -M main
   git remote add origin <YOUR_REPO_URL>
   git push -u origin main
   ```

---

> **Note:** This assignment is documentation‑only (no live code), per the brief. It is production‑grade enough that an engineering team can start execution.

