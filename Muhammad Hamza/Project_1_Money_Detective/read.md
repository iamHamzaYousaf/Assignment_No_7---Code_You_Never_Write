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
Initial Prompt
 Write a script that analyzes my transaction history and finds recurring charges, duplicates, and subscriptions.

Improved Prompt
 Improve the script to group transactions by description similarity, detect monthly recurring payments, and highlight possible duplicates with fuzzy matching.

## Verification Method
- Cross-checked total monthly spending against a known bank balance summary
- Manually verified recurring subscriptions (e.g., monthly charges)

## What Worked  What Didn’t
Worked
- Recurring payment detection was accurate
- Duplicate detection based on similarity worked well

Didn’t Work
- Some merchant names were inconsistent, causing missed grouping
- Needed manual adjustment for fuzzy matching threshold

## Final Result & Learning
Identified forgotten subscriptions and duplicate charges. Learned how messy financial data requires normalization before analysis.

---
