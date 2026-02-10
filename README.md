# BSAN-6070---CA02

# CA02 — Spam Email Detection using Naive Bayes

## Overview
This repository contains my solution for **CA02: Spam eMail Detection using the Naive Bayes Classification Algorithm**.

The goal is to:
- Build a word-frequency feature representation from email text (top **3000** most frequent words)
- Train a **Naive Bayes** classifier on labeled emails (Spam vs Not Spam)
- Predict labels on a held-out test set and report **accuracy**

## Dataset
The dataset is provided via the course (Brightspace) as a ZIP file containing two folders:
- `train-mails/` (training emails)
- `test-mails/` (test emails)

**Important:** Do **not** rename or modify any data folders/files. The notebook is graded against the original structure.

### File naming convention (provided dataset)
- Non-spam emails: `number-numbermsg<number>.txt` (example: `3-1msg1.txt`)
- Spam emails: `spmsg<number>.txt` (example: `spmsga162.txt`)

## Repository Structure
Recommended structure:
