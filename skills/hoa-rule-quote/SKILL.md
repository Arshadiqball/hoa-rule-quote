---
name: hoa-rule-quote
description: "Checks an HOA reply against the rule line in the notice. Use when responding to an HOA fine or warning."
license: MIT
---

# HOA rule quote

The reply quotes the rule line, and it does not invent a penalty.

This is for Owners answering a fine by quoting the rule they were sent. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the source page and the exact line you are quoting.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "page": "Rule 4 says quiet hours are 10 pm to 8 am.",
  "line": "quiet hours are 10 pm to 8 am",
  "anchor": "quiet hours",
  "draft": "Your note cites rule 4. It says quiet hours are 10 pm to 8 am."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft with the source line still in it.

Ask: Ship it, or change it?
