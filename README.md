# statement-timeout-lock

People setting a statement timeout from the budget.

The timeout number is the one in the budget.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/statement-timeout-lock
```

Manual:

```bash
cp -r skills/statement-timeout-lock ~/.claude/skills/statement-timeout-lock
```

## Command

```bash
python skills/statement-timeout-lock/scripts/check.py check skills/statement-timeout-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
