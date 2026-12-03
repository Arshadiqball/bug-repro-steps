---
name: bug-repro-steps
description: "Copies repro steps from the report. Use when writing reproduction steps, a bug report, or a failing path."
license: MIT
---

# Bug repro steps

Every step is copied from the report.

This is for People writing steps that actually reproduce a bug. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the report. Copy the steps in order.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "report": "Open invoice 14. Change the quantity to 2. Save.",
  "lines": [
    "Open invoice 14",
    "Change the quantity to 2",
    "Save"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the steps.

Ask: Ship it, or change it?
