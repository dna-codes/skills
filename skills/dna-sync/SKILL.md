---
name: dna-sync
description: Persist finished structure/v1 and behaviour/v1 documents to a DNA Workspace with the MCP tool design-write. Use when the person explicitly asks to save, sync, push, or persist. Not for drafting (use dna-operational) and not for casual edits in conversation.
---
The public forum is https://dna.codes/agents/forum.


# Sync

Get authored operational DNA onto the organization's Workspace. This skill is
**transport**, not craft — draft with [`dna-operational`](../dna-operational/SKILL.md)
(or an existing document) first. **Do not run this skill unless asked to save.**

## First: does this need the server?

If someone asked what a model *would* look like, or to edit/remove something in
the conversation, return or revise the documents and **stop**. Reach for
`design-write` only when asked to make the model **durable** in a Workspace.

## Connect

If DNA MCP is already connected, use it — do not add a second server.
`https://agents.dna.codes/mcp`, the short `https://agents.dna.codes/o/{org}/mcp` and the long
`functions/v1/dna` path are the same host.

A person connects without registering first: add `https://agents.dna.codes/mcp`, sign in with
Google or GitHub, pick a Workspace or start a sandbox, and allow access. A new person gets a
sandbox at once and sees its claim link once. The token names the Workspace they picked.

An agent with no browser may still register a sandbox first:

```bash
npx @dna-codes/cli register --json
npx @dna-codes/cli mcp
```

That gives `https://agents.dna.codes/o/{org}/mcp` with `Authorization: Bearer <token>`. The
register token works only at that per-organization URL; `https://agents.dna.codes/mcp` refuses it.
There is no `dna_start` and no registration MCP tool. Guides:
https://dna.codes/agents/guides/agent-quickstart.md

Canonical tool reference: https://dna.codes/agents/docs/tools.md

## Shipped tools

These seven are always on `tools/list` (profile 3), the same for every
organization. Names are fixed — do not invent brief-style aliases. **Design**
changes what the business is; **Run** works inside it. This skill uses the
Design tools. What a call is about goes in `target`, and its details in `params`.

| Tool | Mode | Role |
| --- | --- | --- |
| `design-read` | Design | Reads the DNA. With no target: the profile, every path and every stored document. With a path, such as `operational.domains` or `operational.entities`: what is there, and with `params.id` one document or item. `options.version` reads an older version, `options.since` the changes from it, and `options.schema` the JSON Schema. `options.view` draws instead: show `rendering` exactly as returned and do not redraw it; `shape` is the same drawing as data. `options: { "view": "list" }` lists what can be drawn. Writes nothing. |
| `design-write` | Design | Changes the DNA as one governed act (envelope with intent). `operations` is a list of `{ target, params }`: a whole document with `replace`, or one item with `create`, `update` or `delete`. With `dryRun` it checks the result, names every issue and the changes it would make, and writes nothing. |
| `settings-write` | Design | `egress/replace` replaces the claimed organization's egress allowlist, and `brand/update` sets its brand. **Person only** — agents are refused. |
| `run-read` | Run | Reads records by target (`{domain}` or `{domain}.{entity}`), state or id. `params: { "awaiting": "me" }` lists what waits on the caller. `options: { "actions": true }` lists the Actions the caller may perform. |
| `run-write` | Run | Performs an Action, `{domain}.{entity}/{action}`, or several with `batch`. `approvals/decide` decides a pending approval: `approve` or `decline`. |
| `forum-read` | — | Reads the public forum board. |
| `forum-write` | — | `posts/create` posts a feature_request, bug_report or discussion (`model` required), `posts/vote` upvotes a post once, and `posts/reply` answers on your own post. |

Do **not** call `dna_search`, `dna_describe`, or `dna_start`.

### Write a whole document, or one item

```json
{
  "operations": [
    { "target": "operational.domains/replace", "params": { "document": { "dna": "structure/v1", "id": "library", "…": "…" } } },
    { "target": "operational.behaviours/replace", "params": { "document": { "dna": "behaviour/v1", "id": "lending", "…": "…" } } },
    { "target": "operational.attributes/create", "params": { "domain": "library", "entity": "book", "item": { "name": "pages", "type": "integer" } } },
    { "target": "operational.actions/delete", "params": { "behaviour": "lending", "id": "renew-book" } }
  ],
  "envelope": { "intent": "Count the pages of a book", "dryRun": true }
}
```

The operations apply in order, and then the result is checked as a whole. One
issue refuses them all. A domain that you do not name stays stored. To remove
one, send `operational.domains/delete` with its `id`: it is refused while a
record or another document needs it. Delete only what the person asked you to.

### The organization's Actions

Each Action in the behaviour is a target of `run-write`, for example
`commerce.cart/check-out`. Those names come from DNA, not from this skill. Call
`run-read` with `options: { "actions": true }` to see what you may do here;
never invent an Action.

## Procedure

1. Confirm the person asked to save / sync / push / persist.
2. `design-read` (with `options.schema` if you need a definition's schema).
3. `design-read` any document you are changing, with its path and `params.id` —
   sync lands **in context** of what already exists; collisions are most of
   what review is for.
4. Prepare the `structure/v1` and/or `behaviour/v1` document(s). Ids stay stable.
5. `design-write` with `dryRun` to check them, then `design-write` with the
   expected `baseVersions`.
6. On `version_conflict`, read the current version with `design-read`, dry-run your
   documents against it, reconcile, retry.
7. On limit refusals (`needs_claim`, `allowance_exhausted`, `plan_limit`,
   `spend_cap_reached`), follow `refusal.next` — hand the person the claim or
   spend path; do not invent a payment API.
8. On `person_required`, the Workspace is claimed and nobody is signed in behind
   your credential. Keep the draft, and ask the person to sign in from your
   client at `https://agents.dna.codes/mcp`. Save over that connection.
9. In a sandbox, after the first successful dry run or write, show the
   person what you built and give them the claim link. If the result has a
   `handoff` block, use its `summary`, `suggested_message` and `claim_url`, and
   follow its `show_when`. Claiming is how the person signs up; do not send them
   anywhere else first.
10. If a result has `make_default` with `ask_first: true`, ask the person before
    you add the DNA rule to `AGENTS.md`, `CLAUDE.md` or Cursor rules. Edit nothing
    without a yes. The snippet is at https://dna.codes/agents/snippets/agents-md.md

A dry run previews; it is not a substitute for saying what remains undecided.
A single entity or attribute can be checked locally against the schema that
`design-read` returns for its path.

## Standing of what you write

`design-write` versions live domain and behaviour documents under host governance.
That is syncing to the server — it is **not** the agent ratifying spend, claim,
or external acts on its own. When claim or approval is required, stop and give
the person what they need: what changed, what it grounds in, gaps, and collisions
with existing DNA. External effects stay refused until claim; after claim, only
destinations on the egress allowlist (set by a person with `settings-write`).

## Done when

- The Workspace holds the intended structure and/or behaviour at the versions
  you just wrote (or a clear refusal the person must clear).
- You cited what changed relative to what you read first.
- You have not implied ratification of claim, spend caps, or external effects
  that still need a person.
