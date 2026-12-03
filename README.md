# perf-budget

People stating a speed budget from the budget note.

Every number in the draft is already in the notes.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/perf-budget
```

Manual:

```bash
cp -r skills/perf-budget ~/.claude/skills/perf-budget
```

## Command

```bash
python skills/perf-budget/scripts/check.py check skills/perf-budget/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
