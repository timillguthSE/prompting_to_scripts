# prompting_to_scripts

Exercise files for the AI Lunch and Learn, 2026-12-04: **From a good prompt to a reusable script.**

## What's here

| File | What it is |
|------|------------|
| `handout.md` | The six-part prompt template and the five steps from report to script |
| `prompt-workbench.html` | Interactive practice page. Open it in a browser. |
| `data/returns_2026_10.csv`, `data/returns_2026_11.csv` | Fake monthly store-returns reports to practice on |

All data is made up for training.

## The exercise

1. Open this folder in a terminal and start Claude Code.
2. **Look first** (plan mode, Shift+Tab):
   `Read data/returns_2026_11.csv. Tell me the columns, the row count and anything odd. Don't write code yet.`
   Hint: there are two problems hidden in the November file.
3. **Write a six-part prompt** (Context, Task, Inputs, Output, Done when, Limits). Use `handout.md` or the Build tab in `prompt-workbench.html`. Ask Claude for a Python script that summarizes returns by store and reason.
4. **Check it:** run the script, check two store totals by hand in Excel, ask Claude to explain the script line by line, and feed it a broken copy of the file.
5. **Run it on the other month.** No Claude needed.

No solution is included. Compare your results with a colleague's.
