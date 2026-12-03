---
name: load-test-note
description: "Every number is already in the run log. Use when writing a load-test note, a capacity test, or a run summary."
license: MIT
---

# Load test note

Every number in the draft is already in the notes.

This is for People reporting a load test from the run log. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the notes. Use only numbers that appear there.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "notes": "The run held 50 users for 10 minutes.",
  "draft": "The run held 50 users for 10 minutes."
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
