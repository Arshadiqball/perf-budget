---
name: perf-budget
description: "Every number in the budget line is already in the note. Use when writing a performance budget, a speed target, or a page budget."
license: MIT
---

# Performance budget

Every number in the draft is already in the notes.

This is for People stating a speed budget from the budget note. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the notes. Use only numbers that appear there.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "notes": "The page budget is 200 KB and 2 seconds.",
  "draft": "Keep the page under 200 KB and 2 seconds."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the note it came from.

Ask: Ship it, or change it?
