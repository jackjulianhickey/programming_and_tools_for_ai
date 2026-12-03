# Programming and Tools for Artificial Intelligence

**Author:** Jack Hickey  
**Institution:** University of Galway  
**Module:** CT5148  

## Overview
This repository contains my continuous assessment portfolio for the Programming and Tools for AI module. It includes weekly lecture slides, Python problem set implementations, reference solutions, self-check test suites, interview preparation guides, and past exam papers.

The primary goal of this repository is to document my problem-solving process, demonstrate clean software engineering practices, and serve as a revision tool for the final written exam.

## Repository Structure
Every weekly folder follows a consistent layout (`W0X/` for exercises, `W0X_Solutions/` for reference solutions, `lec0X.pdf` for lecture slides, and `selfcheck.py` for automated doctest verification):

* [`week_00/`](./week_00/) – [`week_04/`](./week_04/), [`week_06/`](./week_06/) – [`week_09/`](./week_09/): Weekly Python exercises, solutions, lecture slides, and `selfcheck.py` runners.
* [`assignment_01/`](./assignment_01/): Mid-semester portfolio submission (Weeks 1–4 exercises, self-check suite, and submission archive).
* [`assignment_02/`](./assignment_02/): Second portfolio submission (Weeks 6–9 exercises, self-check suite, and submission archive).
* [`notes/`](./notes/): Exercise-by-exercise interview preparation guides and complexity cheat sheets ([Master Playbook](./notes/README.md)).
* [`exam_papers/`](./exam_papers/): Past exam papers (`Exam_Paper_23.pdf` – `Exam_Paper_26.pdf`).

## Environment & Running Checks
To run the code and self-checks locally:
1. Ensure Python 3.9+ is installed (with `numpy`, `pandas`, `scipy`, `matplotlib`, and `scikit-learn` for Weeks 8–9).
2. From any weekly folder (e.g., `cd week_06`), run:
   ```bash
   python selfcheck.py W06
   ```

## AI Usage & Feedback Log
In accordance with module policy, AI tools (LLMs) are used strictly for **feedback and refactoring** after a genuine first attempt is made.

---

## Semester Index & Exam Prep

| Week | Topic | Core Concepts (Exam Prep) | Study Guide | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Week 0** | [Environment Setup](./week_00/) | Python Setup, Tooling & Self-Check Verification | — | 🟢 Complete |
| **Week 1** | [Intro & Python Basics](./week_01/) | Loops, Slicing, Accumulators, Functions, Closures, Newton's Method, GCD | [W01 Notes](./notes/W01_Interview_Prep.md) | 🟢 Complete |
| **Week 2** | [Dictionaries & N-Grams](./week_02/) | Dictionaries, Tallying, Grouping, N-Gram Language Models, File/JSON I/O | [W02 Notes](./notes/W02_Interview_Prep.md) | 🟢 Complete |
| **Week 3** | [Trees, Recursion & JSON](./week_03/) | Tree Traversal, Recursion, Generators (`yield`), Bill of Materials (BOM), JSON I/O | [W03 Notes](./notes/W03_Interview_Prep.md) | 🟢 Complete |
| **Week 4** | [Hash Tables & Dict Internals](./week_04/) | Hash Functions, Buckets, Collisions, Python Data Model, Computational Complexity | [W04 Notes](./notes/W04_Interview_Prep.md) | 🟢 Complete |
| **Week 5** | [Review & Assignment 1](./assignment_01/) | Mid-semester consolidation, portfolio review & [Assignment 1](./assignment_01/) submission | — | 🟢 Complete |
| **Week 6** | [Graph Search & State Spaces](./week_06/) | State Space Representation, BFS, DFS, Dijkstra's Algorithm, Priority Queues, Shortest Path | [W06 Notes](./notes/W06_Interview_Prep.md) | 🟢 Complete |
| **Week 7** | [Dynamic Programming & Sequence Alignment](./week_07/) | Memoization vs Tabulation, Rolling-Row DP, Levenshtein Distance, Traceback, DTW | [W07 Notes](./notes/W07_Interview_Prep.md) | 🟢 Complete |
| **Week 8** | [NumPy, Vectorisation & Broadcasting](./week_08/) | Vectorisation, Broadcasting Rules, Boolean Masking, Axis Reductions, Fancy Indexing, `@` | [W08 Notes](./notes/W08_Interview_Prep.md) | 🟢 Complete |
| **Week 9** | [Pandas, Data Analysis & ML Pipelines](./week_09/) | DataFrames, `groupby`, Imputation, `pivot_table`, One-Hot Encoding, KNN & Reproducible Paper | [W09 Notes](./notes/W09_Interview_Prep.md) | 🟢 Complete |

---

## Assignments & Continuous Assessment

| Assessment | Scope | Folder & Submission Archive | Status |
| :--- | :--- | :--- | :--- |
| **Assignment 1** | Weeks 1–4 Portfolio (`W01`–`W04` exercises & self-check) | [`assignment_01/`](./assignment_01/) ([`submission_26257770.zip`](./assignment_01/submission_26257770.zip)) | 🟢 Submitted |
| **Assignment 2** | Weeks 6–9 Portfolio (`W06`–`W09` exercises & self-check) | [`assignment_02/`](./assignment_02/) ([`submission_26257770.zip`](./assignment_02/submission_26257770.zip)) | 🟢 Submitted |
