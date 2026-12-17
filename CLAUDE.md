# Project: civic complaint triage (learning project, not a product)

Rules:
- Split data by time, never randomly. The test set is touched only in the final evaluation script.
- Report per-category precision and recall and a confusion matrix, never accuracy alone.
- Always compare against a majority-class baseline.
- Never use the test set for choosing models or settings.
- Explain each step in plain language before writing code. I am a beginner.
- Small steps. One stage at a time. Stop after each stage and wait for me.
- Write a test for any data-cleaning function.
- Never invent or generate data. If the data does not support the task, say so instead of working around it.
- Use the .venv in this folder. Do not install packages globally.

Team rules:
- Two people work on this. Each works only on files they own.
- Never work on main. Create a branch named yourname/task, and open a pull request.
- Before starting any session, run git pull.
- Data is never committed. Anyone can recreate it with src/data/download.py.
- Exception to "never invent data": tiny hand-written fixtures inside tests/ are allowed, clearly labelled as fake, and never used for training or reported results.
