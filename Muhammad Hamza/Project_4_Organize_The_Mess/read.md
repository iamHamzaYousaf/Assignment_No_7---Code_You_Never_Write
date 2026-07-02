# Project 4 — Organize the Mess (Files You Forgot) 📁

## Problem It Solves
Safely organizes messy folders by identifying duplicates, large files, and categorizing content without risking data loss.

## AI Tool(s) Used
- ChatGPT
- Python (os, shutil, hashlib)

## Prompts Used
Initial Prompt
 Write a script that organizes my folder by file type and finds duplicates.

Improved Prompt
 Add a safe dry-run mode, duplicate detection using file hashing, and ensure no file is deleted without confirmation.

## Verification Method
- Compared original folder vs backup copy
- Checked file counts before and after execution
- Spot-checked moved files

## What Worked  What Didn’t
Worked
- Duplicate detection using hashing was accurate
- File grouping by type worked well

Didn’t Work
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

