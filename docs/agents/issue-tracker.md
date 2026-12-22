# Issue tracker: Forgejo

Issues and PRs for this repo live in the private Forgejo project `jprevc/pxweb`.
Use the `fj` CLI for all operations, run from the checkout: the Bosgame account
selects the private instance. On the desktop use
`fj -H bosgame.tail5f8724.ts.net:9443` in place of `fj`.

- Find work with `fj issue search --state open`.
- Read both `fj issue view N` and `fj issue view N comments`. Follow linked decisions.
- Create a ticket with `fj issue create "Title" --body "Details"`.
- Comment with `fj issue comment N "Message"`.
- Push with `git push -u origin HEAD`. Open a PR with
  `fj pr create "Title" --base main --head "$(git branch --show-current)" --body "Closes #N. Checks ..."`.
- Read `fj pr view N`, `fj pr view N comments` and `fj pr view N diff`.
  Check the Forgejo review page for inline threads if the CLI omits them.
  Update the same branch when responding to feedback.

Report access failures explicitly. An unreadable discussion is different from an empty one.

When a skill says "publish to the issue tracker", create a Forgejo issue; when it
says "fetch the relevant ticket", read it as above.

## Labels

`fj` cannot edit labels. Never read `keys.json` or any other credential file, and
never call the Forgejo API directly; if a label needs changing, say so on the issue.
`ready-for-agent` is the owner's start signal: never add or remove it, or any other
triage label, unless the issue says so in as many words. See
[triage-labels.md](triage-labels.md).
