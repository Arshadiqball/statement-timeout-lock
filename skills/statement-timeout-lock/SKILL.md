---
name: statement-timeout-lock
description: "Checks that the timeout is the number in the budget. Use when writing a database timeout."
license: MIT
---

# Statement timeout

The timeout number is the one in the budget.

This is for People setting a statement timeout from the budget. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "spec": "budget statement timeout 1500",
  "anchor": "statement timeout",
  "draft": "Set the statement timeout to 1500."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
