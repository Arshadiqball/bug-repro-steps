# bug-repro-steps

People writing steps that actually reproduce a bug.

Every step is copied from the report.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/bug-repro-steps
```

Manual:

```bash
cp -r skills/bug-repro-steps ~/.claude/skills/bug-repro-steps
```

## Command

```bash
python skills/bug-repro-steps/scripts/check.py check skills/bug-repro-steps/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
