# Agent instructions

Offload, Store, Resize & Optimize with Cloudflare Images - plugin for WordPress.

## Org rules

The org engineering rules are the statements in [`blavity/governance`](https://github.com/blavity/governance/tree/main/statements) under `statements/`. Before a change to code, infrastructure, CI, auth, data handling, docs or dependencies, use the `statements` skill to load the domains the change touches. Outside a `blavity/governance` checkout, read the skill and the statement files with `gh`:

```bash
gh api repos/blavity/governance/contents/.claude/skills/statements/SKILL.md -H "Accept: application/vnd.github.raw"
gh api repos/blavity/governance/contents/statements/invariants.yaml -H "Accept: application/vnd.github.raw"
```

If a read fails, say so. Do not act on a rule from memory.

- An `enforced` statement blocks a merge. An `approved` statement is advice. If you depart from one, say why in the pull request.
- Cite a statement id, for example `api.openapi-contract`. ADRs are retired and are history only. Do not cite an ADR as a rule.
- Org rules change only through a pull request to `statements/` in `blavity/governance`. An org rule wins over a repo-local rule (`conventions-and-docs.org-rules-win`).

## Agents

An agent opens pull requests. One human merge is the approval. The session that wrote a change does not merge it. An agent never merges to a protected branch. A proposer is a registered machine identity or an owner-identity session (`invariant.merge-is-the-approval`, `agents.registered-proposer`).

## Invariants

These are copied from `statements/invariants.yaml`, and that file wins on any difference. Every invariant is `enforced`. If a change would break one, stop and say so. A departure is allowed only under an unexpired entry in `statements/exceptions.yaml` that names the invariant and covers the exact scope. Cite the entry id in the pull request.

<!-- invariants:none:begin -->

No invariant group applies to this repo: it has no infrastructure, credential or deployment role, and no sign-in, personal data or model calls. Read `statements/invariants.yaml` before a change that adds one of these, and apply the group that then applies.

<!-- invariants:none:end -->

## Repository conventions

- Package manager: Composer. Run the scripts declared in `composer.json`.
