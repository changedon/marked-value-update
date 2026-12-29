# marked-value-update

[![marked-values](https://github.com/changedon/marked-value-update/actions/workflows/marked-values.yml/badge.svg)](https://github.com/changedon/marked-value-update/actions/workflows/marked-values.yml)

A comment next to a value names the official figure it copies. The day that figure changes, a pull request writes the new one, with the day it runs from, the publisher and the proof page.

```js
export const SMIC = 12.31; // changedon: fr-smic-hourly-gross
```

[![Use this template](https://img.shields.io/badge/Use_this_template-1f883d)](https://github.com/changedon/marked-value-update/generate)

## Set up

1. Click **Use this template**, then **Create a new repository**.
2. In Settings > Actions > General, tick **Allow GitHub Actions to create and approve pull requests**.
3. In Actions, open **marked-values** and click **Run workflow**. It then runs every day at 07:20 UTC.

In an existing project, copy the workflow and mark your own values.

`AGENTS.md` asks a coding agent (Claude Code, Codex, Cursor) that adds an official number to read it on changedon.com, to mark it and to run `npx -y changedon check`. Delete the file if you do not want that rule.

## What the example holds

| File | Marked | On 28 December 2026 |
| --- | --- | --- |
| `example/pay.js` | French minimum wage, left at 12.31 on purpose | [a pull request](https://github.com/changedon/marked-value-update/pulls) to 12.51 |
| `example/pay.js` | United Kingdom minimum wage, 12.71 | a draft to 13.21, announced for 1 April 2027 |
| `example/vat.js` | the list `eu-standard-vat-rates`, Estonia left at 22 on purpose | a pull request to 24 |
| `example/rates.json` | European Central Bank deposit rate and the day it runs from, named in `example/rates.changedon.json` | up to date |
| `example/page.md` | French disability allowance, written `1 041,59 €` | up to date |

These three pull requests stay open here as examples.

## Find a reference code

```sh
npx -y changedon check_reference_value reference="minimum wage"
```

What may be marked, how, and when nothing is written: [Mark a fact](https://github.com/changedon/changedon/blob/main/docs/action.md#mark-a-fact).

Workflows do not start by themselves on a pull request opened with the default token. To have your checks run on it, give the action a `token` of your own.

## Source

The data comes from [changedon.com](https://changedon.com), which keeps every version of public registers and dates each change. Its calls need no API key and are limited to 1,000 per hour per IP address.

MIT licence.
