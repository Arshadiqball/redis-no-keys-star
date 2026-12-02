# redis-no-keys-star

People scanning Redis without blocking the server.

The note does not contain keys *.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/redis-no-keys-star
```

Manual:

```bash
cp -r skills/redis-no-keys-star ~/.claude/skills/redis-no-keys-star
```

## Command

```bash
python skills/redis-no-keys-star/scripts/check.py check skills/redis-no-keys-star/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
