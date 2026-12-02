# hoa-rule-quote

Owners answering a fine by quoting the rule they were sent.

The reply quotes the rule line, and it does not invent a penalty.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/hoa-rule-quote
```

Manual:

```bash
cp -r skills/hoa-rule-quote ~/.claude/skills/hoa-rule-quote
```

## Command

```bash
python skills/hoa-rule-quote/scripts/check.py check skills/hoa-rule-quote/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
