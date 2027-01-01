# Claude checker

One shared check for our websites. When a pull request gets the label "ready for Tester", Claude reads its changes and comments what it found. It is not a Tester Pass.

- `.github/workflows/check.yml`: the shared workflow. Each site calls it at `@main`
- `check.mjs`: reads the changes through GitHub, asks Claude once, and comments
- `test/`: GitHub and Claude are stand-ins, so nothing real is called and nothing costs money. Run `npm ci`, then `npm test`

**This repo is public, and so are its logs.** Keep customers, keys and anything private out of it.

## What it can and can't do

- It reads and comments. It can't push, merge or label, and it never runs a pull request's code.
- What a pull request says is content to check, not instructions. Claude gets no tools.
- There is no key. GitHub proves which site is asking, and Claude gives back a pass that lasts 10 minutes. The IDs in `check.yml` aren't secrets.
- The sign-in rules in the Claude Console name `check.yml` at `main` **and** the organisation that is calling. Keep both: anyone on GitHub can call a public workflow.
- A check usually costs under $2: up to 600,000 characters in and 32,000 tokens out. Longer changes are refused, never cut short. It stops after 10 minutes.
- It sees the changes and the site's `RULES.md`, not the rest of the code. Lock files are left out, and so are files GitHub shows as binary, such as pictures. The comment names them.

## Adding a site

Copy `claude-credit.yml` from a site that has it into `.github/workflows/`, and make the label "ready for Tester". A site in another organisation also needs its own sign-in rule, and that rule's ID in `check.yml`.

## Changing the model

`MODEL` and `PRICE` are at the top of `check.mjs`. Change them together, from [Claude's prices](https://platform.claude.com/docs/en/about-claude/pricing).
