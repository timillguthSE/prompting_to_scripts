# Handout: Six-Part Prompts and Report Scripts

*AI Lunch and Learn, 2026-12-04*

## The six parts

```
## Context
Who you are, who reads the result, which project.
## Task
One verb + one object. ("Summarize returns by store", not "analyze this")
## Inputs
File paths, column names, rough size. Fake sample rows if it helps.
## Output
Exactly what comes back and where it's saved. Paste a sample line if you can.
## Done when
How you'll check it worked. ("Two totals I check by hand match")
## Limits
What not to do or touch. ("Standard library only. Never edit the input file.")

Before you start, ask me any questions you need answered. Don't guess.
```

XML-style tags (`<context>…</context>`) work just as well as headings. Pick one and be consistent.

## Words that cause trouble
| Instead of | Say |
|---|---|
| "Analyze" | "Find which categories grew month over month" |
| "Clean up" | "Split main() into functions; output must not change" |
| "Everything" | "These three numbers, for this reader" |
| "Fix the bug" | "Fix the KeyError in parse_order() when ship_date is missing" |

**Never paste** passwords, tokens, keys, customer data or card numbers. If you aren't sure, ask your supervisor first.

## Report → script in five steps
1. **Look first** (plan mode): "Read the file, tell me the columns and anything odd. Don't write code yet."
2. **Write the six-part prompt** for the script.
3. **Let Claude write it** in manual mode and read the diff.
4. **Check it:** run it, check two numbers by hand, ask Claude to explain it line by line, and feed it a broken file.
5. **Run it again next month.** No Claude needed and no tokens used.

**Script, not prompt, when** the steps are the same every time. **Skill, not script, when** each run needs judgment. (Kickoff decision.)

Try it: [Prompt Workbench](https://claude.ai/artifact/5B79EBJenLx6x12K9tTo87) · Reference: [guide 13](../../office-hours/guides/13-better-prompts.md), [guide 06](../../office-hours/guides/06-automating-reports.md)
