# AI Assisted Development — Project Report

## Overview

This repository contains four AI-assisted mini-projects completed as part of a practical learning assignment.  
Each project demonstrates how AI can be used to analyze real-world data, generate working scripts, and support decision-making in personal finance, education, data reconciliation, and file organization.

---

# Project 1 — Money Detective 💰

## Problem It Solves
Detect hidden financial leaks such as recurring subscriptions, duplicate payments, and unusual spending patterns from raw transaction history.

## AI Tool(s) Used
- ChatGPT

## Prompts Used
**Initial Prompt:**
> Write a script that analyzes my transaction history and finds recurring charges, duplicates, and subscriptions.

**Improved Prompt:**
> Improve the script to group transactions by description similarity, detect monthly recurring payments, and highlight possible duplicates with fuzzy matching.

## Verification Method
- Cross-checked total monthly spending against a known bank balance summary
- Manually verified recurring subscriptions (e.g., monthly charges)

## What Worked / What Didn’t
**Worked:**
- Recurring payment detection was accurate
- Duplicate detection based on similarity worked well

**Didn’t Work:**
- Some merchant names were inconsistent, causing missed grouping
- Needed manual adjustment for fuzzy matching threshold

## Final Result & Learning
Identified forgotten subscriptions and duplicate charges. Learned how messy financial data requires normalization before analysis.

---

# Project 2 — What’s My Grade, Really 📊

## Problem It Solves
Calculates accurate academic grades based on real teacher-specific grading rules including weights, drops, and special conditions.

## AI Tool(s) Used
- ChatGPT

## Prompts Used
**Initial Prompt:**
> Write a script that calculates my grade based on scores and grading rules.

**Improved Prompt:**
> Include support for weighted categories, dropped lowest scores, and calculate required final exam score to reach a target grade.

## Verification Method
- Manually calculated one category average
- Compared with script output for consistency

## What Worked / What Didn’t
**Worked:**
- Weighted grading logic was accurate
- Final exam score prediction worked correctly

**Didn’t Work:**
- Edge cases with dropped scores required extra logic refinement

## Final Result & Learning
Got a precise understanding of actual grade standing and required final exam score. Learned how grading systems vary widely beyond simple averages.

---

# Project 3 — The Books Don’t Match 🧾

## Problem It Solves
Reconciles mismatched financial records between expected totals and messy payment logs with inconsistent formatting.

## AI Tool(s) Used
- ChatGPT

## Prompts Used
**Initial Prompt:**
> Write a script that compares expected total payments with messy transaction records and finds mismatches.

**Improved Prompt:**
> Add support for inconsistent names, partial matches, and rule-based mapping of ambiguous entries.

## Verification Method
- Compared computed total against known hand-counted amount
- Verified 2–3 individual transactions manually

## What Worked / What Didn’t
**Worked:**
- Correctly identified missing and unmatched payments
- Rule-based mapping helped resolve ambiguity

**Didn’t Work:**
- Some ambiguous names still required manual interpretation

## Final Result & Learning
Successfully identified missing amounts and follow-ups. Learned how reconciliation depends heavily on clean mapping rules.

---

# Project 4 — Organize the Mess (Files You Forgot) 📁

## Problem It Solves
Safely organizes messy folders by identifying duplicates, large files, and categorizing content without risking data loss.

## AI Tool(s) Used
- ChatGPT
- Python (os, shutil, hashlib)

## Prompts Used
**Initial Prompt:**
> Write a script that organizes my folder by file type and finds duplicates.

**Improved Prompt:**
> Add a safe dry-run mode, duplicate detection using file hashing, and ensure no file is deleted without confirmation.

## Verification Method
- Compared original folder vs backup copy
- Checked file counts before and after execution
- Spot-checked moved files

## What Worked / What Didn’t
**Worked:**
- Duplicate detection using hashing was accurate
- File grouping by type worked well

**Didn’t Work:**
- Large folder scans were slow
- Required careful testing to avoid accidental moves

## Final Result & Learning
Organized messy folders safely and discovered duplicate files. Learned the importance of dry-run and backup-first workflows.

---

# Overall Tools Used

- ChatGPT (primary AI assistant)
- Python (data processing and automation)
- Manual verification (for accuracy checking)

---

# Key Takeaways

- AI is powerful for analyzing messy real-world data
- Verification is always necessary (AI is not automatically correct)
- Proper prompts dramatically improve output quality
- Safety (especially for file operations) is critical
- Translating real-world rules into logic is the hardest and most valuable step

---

# Repository Structure
