---
name: dna-operational
description: Author operational DNA — structure (ontology) and behaviour (actions, operations, workflows, policies) as structure/v1 and behaviour/v1 documents in the conversation. Use when modelling how a business works, naming entities and relationships, defining what can happen and who may do it, or writing domain rules that must not live in application code. Default is draft-only — never apply/save unless the person asks. Not for pushing finished documents to a server (use dna-sync only on explicit save), or product/technology DNA offerings.
---
The public forum is https://dna.codes/agents/forum.


# Operational DNA

Craft the organization's **operational** model as DNA documents. Do not invent
business rules in code when they belong here. Surfaces (MCP tools, HTTP, UI)
are derived from this model — they do not define it.

Later offerings (`dna-product`, `dna-technical`) will cover other slices. This
skill is only operational DNA: what the business is made of, and what it does.

## Two documents

| Kind | `dna` | Owns |
| --- | --- | --- |
| Structure | `structure/v1` | Domain vocabulary — entities, attributes, relationships |
| Behaviour | `behaviour/v1` | What that domain does — Actions, Operations, Workflows, Policies, Defaults |
| Access | `access/v1` | Who may do what at the organization or one workspace — groups (organization only), policies, defaults (experimental) |
| View | `view/v1` | A layout of records for one job — sections, columns, params — that `design-read` draws (experimental) |

Author **structure first**, then behaviour that names that domain. A set holds
at most one behaviour document per domain. Ids are kebab-case and stable once
written.

**Stay in the conversation.** Do not call `design-write` without `dryRun`, and do not
read stored DNA unless the craft needs it. Optional, when MCP is connected:
`design-read` with `options: { "schema": true }` for the live JSON Schemas. To
show a person stored DNA as a diagram, call `design-read` with `options.view`
and show its `rendering` exactly as returned; do not draw your own. Without MCP, follow the shapes below and
https://dna.codes/agents/docs/definitions.md. The human-readable companion is
https://dna.codes/docs/operational.

### From a source to a model

Read the whole conversation, document or codebase first. Then work in this order:

1. **Domains.** Ask who defines each noun. An entity goes in the domain that defines it, an
   Operation in the domain that performs it, and a workflow in the domain accountable for it.
2. **Entities.** Ask whether two nouns are one thing, or one noun is two: a deal is not a loan.
   Give an entity a state only when the business talks about its states.
3. **Relationships.** Write one each time the business says that two things are connected.
4. **Actions.** A different meaning is a different Action: `cancel` and `void` are two, although
   both end an order. A different performer is a different Operation on the same Action.
5. **Workflows.** Write only the paths somebody described. When nobody said what happens after a
   payment fails, leave that path out and ask.

## Structure (`structure/v1`)

A **domain** is a vocabulary, not a tenant and not a database. Three firms in
one deal can share a `parties` vocabulary and differ by instances.

```json
{
  "dna": "structure/v1",
  "id": "commerce",
  "name": "Commerce",
  "description": "Orders and what they contain.",
  "uses": ["parties"],
  "entities": [],
  "relationships": []
}
```

- **Entity** — a kind of thing the domain knows about (attributes, including
  state when the entity has a lifecycle).
- **Relationship** — an edge between entities (including into domains named in
  `uses`), read as from, name, to: `customer` — places → `order`. The edge is the
  fact. Its optional `attribute` (`order.customer`) names the reference that
  stores it. Leave out `cardinality` when nobody said it. A connection with facts
  of its own, such as a cart line, is an entity.
- **`uses`** — other domain ids whose entities this one may refer to.
- **Union reference** — a reference whose `entity` lists two or more entities,
  `"entity": ["parties/person", "parties/organization"]`, points at one record
  of any of them. Its value names the entity: `{ "entity": "parties/person",
  "id": "p-ada" }`. Use it for a payer, a holder or an assignee that may be a
  person or a firm, not two optional references.
- **Value rules** on an attribute or an Action's input say what a value must
  look like, in JSON Schema's words: `format` (`email` or `uri`), `pattern`,
  `minLength` and `maxLength` on a `string`, and `minimum` and `maximum` on a
  `number` or an `integer`. Write the rule the business enforces, not one
  you guess: `{ "name": "email", "type": "string", "format": "email" }`, or a
  password with `minLength: 8` and a `pattern` whose `description` says what
  it asks for, because a refusal quotes the description. A password typed
  twice is a second input with `"sameAs": "password"`. The tool, the server
  and the form all refuse a value that breaks a rule, so a direct API call
  cannot skip it.
- **Unit** on a `number` or an `integer` says what it counts, so a person reads
  "$530,000", "31%" or "30 days". Money stays two attributes, and the amount
  names the other: `"unit": { "attribute": "currency" }`. A part of one, such as
  0.31, has `"unit": "share"`. Anything else is a unit such as `day`, `month` or
  `kilogram`; the schema of `operational.attributes` has the list. Give an Action's input the same unit as
  the attribute it sets. A plain count, such as a quantity or a score, has none.

Do not put Actions, policies, or workflows in a structure document.

### Extending another domain's entity

An entity has **one** owning domain. Never declare `customer` twice. When a
domain needs more facts about an entity another domain owns, name that domain
in `uses` and declare an **extension**:

```json
"extensions": [
  {
    "entity": "customers/customer",
    "description": "A customer as lending sees them.",
    "attributes": [
      { "name": "creditProfile", "type": "enum", "values": ["prime", "near-prime", "subprime"] }
    ]
  }
]
```

- An extension attribute is never a `state`, and never repeats a name the
  owner (or another extension of that entity) already uses.
- This domain's behaviour may declare Actions on the extended entity that change
  **only** the extension's attributes.
- To change the owner's attributes or state, declare an Operation on an Action
  the owner declares (`customers/customer.flag-risk`), or let the owner react to
  an event. Never add an Action to another domain's entity.

## Behaviour (`behaviour/v1`)

A behaviour document describes **one** structure domain.

```json
{
  "dna": "behaviour/v1",
  "id": "commerce-behaviour",
  "name": "Commerce behaviour",
  "description": "What commerce allows.",
  "domain": "commerce",
  "roles": [{ "id": "merchant", "name": "Merchant", "description": "The store that sells and ships." }],
  "actions": [],
  "operations": [],
  "workflows": [],
  "policies": []
}
```

### Roles: who can and who does

A **role** is a kind of participant in the domain (`underwriter`, `target`,
`merchant`), declared once in `roles` as `{ id, name, description? }`. A role
never names a firm or a person: which party or agent fills it is the
organization's fleet, not the domain.

- **Can do:** an Action's `actors` lists the role ids that may perform it, and
  it is enforced. Anyone outside them is refused before policies run. Omit it
  when the roles of its Operations are all that may perform it. An Action with
  neither can be performed by nobody.
- **The public:** everybody who acts fills a role, somebody without an account
  too. For an Action open to anyone, declare that role, such as `visitor`, and
  name it. Where a `shopper` may do all a visitor may, give `shopper` the line
  `"is": "visitor"`.
- **Does:** an Operation's `actor` is the one role id that performs it in a
  workflow.
- **Specializes:** a role may declare `"is": "underwriter"`, the one role it
  specializes. Who fills `senior-underwriter` fills `underwriter` too, so an
  Action's `actors` names `underwriter` alone. No cycles.
- In a condition, `{ "role": "senior-underwriter" }` holds when the principal
  fills that role. A `route` or `require_approval` effect names roles:
  `{ "effect": "require_approval", "performer": "role", "refs": ["committee"] }`.

### Action

One capability of one entity: inputs, outputs, whether it is `readOnly`,
whether it is `external` (reaches outside DNA), optional `actors`, and optional
`transition` (`from` → `to` on the entity's state). Complete enough to become a
tool — every surface that calls it is derived from it. Its outcome is the
entity's new state (`approve` leaves a loan `approved`): write no separate
"done" wording.

- **Name it with the verb alone: `Ask`, `Approve`, `Deny`.** The name stands on
  a button and on the line between two steps, where a person sees what it is
  about. Add a second word only when the verb does not say enough, such as
  `Take Back` or `Mark Paid`, and never `Mark as Paid`. The step carries the
  longer words, such as `Ask for a refund`.
- **An input whose name matches an attribute of the Action's entity is written
  to the record.** `update-item` on an `active` item, with `from: [active]` and
  `to: active`, sets the `buyQuantity` and `notes` it is given and keeps the
  attributes it is not given. An input never sets the state: only `transition.to`
  does. The result names each change in an `updated` effect.
- **An output that refers to one record of another entity creates that
  record.** `add-line` on a `shopping-list`, with the output `line` →
  `shopping-line`, makes a line each time it runs. The line holds the inputs
  whose names match its attributes, the list in its reference to
  `shopping-list`, and its initial state. The result names the line under
  `output.line`.
- **An output with `many` values creates nothing,** unless an input of the same
  name pairs it. Then the input is **nested**: a list of objects, each the
  attributes of a record the act creates. `submit-sales-report` with input and
  output `lines` → many `sale` creates the report and one sale per line in one
  act, each referring to the report. A bad line refuses the whole act with its
  path (`/lines/1/units`). Items do not nest.
- **A reference input only names a record.** To change or remove that record,
  declare an Action on the record's own entity, for example `remove` on
  `shopping-line` that moves it to `removed`. When the organization holds
  records of the referenced entity, the id must name one of them, or the act
  is refused `invalid_request`. A reference to an entity with no records
  (an id kept elsewhere) is not checked.
- **A record with no state is in its entity's `initial` state.** This includes
  a record seeded before its entity had a state attribute.
- **Changing an instance's `values` updates its record when you save,** but only
  the values no Action has changed since. `design-write` names the values it wrote
  under `updated` and the ones it left under `kept`. It never moves the state.

### Operation

One Action, performed by one **actor** (a role id) on one **target** (target
defaults to the Action's entity). Workflows are written over Operations so the
same Action can appear twice with different performers.

- **Fixed inputs:** `"with": { "kind": "author" }` fixes an input to a literal.
  An act performs the Operation whose actor the caller fills and whose fixed
  values match; the caller need not send them. One Action, two Operations,
  instead of `open-author-account` and `open-publisher-account`.
- **Triggers:** an Operation may start with no one asking.
  - `"trigger": { "entity": "order", "state": "cancelled" }`: each time a
    record of that entity enters that entity state (not a workflow state).
  - `"trigger": { "every": "P1M" }`: once per calendar period, in UTC
    (`PT1H`, `P1D`, `P1W`, `P1M`, `P3M`, `P6M`, `P1Y`).
  - `via: [{ "entity": "shipment", "by": "order" }]` walks back to the records
    acted on; `via: [{ "attribute": "statement" }]` walks forward. Each record
    the Action can start from is acted on once.
  - `each: { "path": "account.outlets", "as": "outlet" }` acts once per item of
    a `many` attribute, with the item as that input.
  - `when` is a condition on each record acted on (`target`).
  - The triggered act gets the triggering record in its one reference input to
    that entity. A trigger makes work due for the role; whoever fills the role
    does it, and policies still govern it. Never write a trigger chain that
    leads back to its start (`trigger-cycle`).

### Workflow

A state machine over Operations for a multi-step process.

- **Name each state by its work or its outcome.** A state that is not final is
  the work done in it, a verb and a noun ("Review findings"). A final state is
  the outcome ("Signed off"). Ids stay short and never change.
- **A transition** is `{ on, status?, when?, to }`. `on` names an Operation of the
  state, or `all` for any one of them.

  | Write | Moves on when |
  | --- | --- |
  | `{ "on": "pack-order", "to": "packed" }` | `pack-order` completes |
  | `{ "on": "authorize-payment", "status": "failed", "to": "payment-declined" }` | `authorize-payment` fails |
  | `{ "on": "check-stock", "when": { "field": "stock", "equals": "short" }, "to": "cancelling" }` | it completes with that output |
  | `{ "on": "all", "status": "failed", "to": "voiding" }` | any Operation of the state fails |

  Give every state a way in.
- **`mainPath`** lists the state ids of the usual path, from `initial`, each
  reachable from the one before. It may end at a long-lived state that is not
  final (`production`).
- **Sub-workflow:** a state with `workflow` runs another workflow of the same
  document, and a transition whose `on` names it waits for it to end. Guard on
  how it ended with `"when": { "final": "unusable" }`.
- **Parallel work:** a state with `workflows` (two or more) runs them at the
  same time. A transition guarded by `"when": { "workflow": "credit", "final":
  "unusable" }` leaves as soon as that one ends that way and stops the others.
  An unguarded transition on a region waits for all of them. Put guarded
  transitions first. The state's own Operations (a withdrawal) leave at once.
- **Guard on the record:** a transition's `when` may be a condition on the
  record the workflow runs on, after the act: `{ "subject": "target", "path":
  "purpose", "op": "in", "value": ["rate-and-term-refinance"] }`. A condition
  that cannot be read does not hold. Keep an unguarded fallback after it.

### Policy (who may do what, and business rules)

Every rule is one policy: `{ id, description, target?, actions, when?, effect,
priority? }`. Permissions and business validation share this grammar — do not
hand-write a second rule language in code.

```json
{
  "id": "editors-release-titles",
  "description": "Editors, and agents acting for one, read and release titles.",
  "target": "distribution/title",
  "actions": ["run:read", "release"],
  "when": { "anyOf": [
    { "group": "editors" },
    { "allOf": [
      { "subject": "actor", "path": "kind", "op": "eq", "value": "agent" },
      { "group": "editors", "principal": "actingFor" }
    ] }
  ] },
  "effect": { "effect": "allow" }
}
```

- `target` is what the policy applies to, relative to the workspace: a domain
  (`distribution`) or an entity (`distribution/title`). It covers everything
  under it. Omit it to mean the document's home (its domain, workspace or
  organization). Never a record id, never an Action. Cedar and IAM call
  `target` the `resource`.
- `actions` lists named Actions (`release`, or `behaviour-id/release` from a
  document this one uses), the built-in action groups, or both. The groups are
  fixed: `design:read` / `design:write` (the model), `run:read` / `run:write`
  (records), and `administer` (policies and defaults at or under the target).
  A Design right gives no Run right, and the reverse.
- `effect` is `allow`, `deny`, `route` or `require_approval`. Every applicable
  policy counts, at any target, and the most restrictive wins: `deny`, then
  `require_approval`, then `allow`. A narrower allow cannot undo a wider deny or
  approval. Write an exception on the policy it relaxes, as a `not` in its
  `when`.
- `route` allows the act and names who performs it. In a domain, route to a
  role, never to a named agent or person. When routes compete, the
  deepest target wins, then the higher integer `priority`. `priority` has no
  other use.

### Conditions

`when` is closed: predicates, `allOf`, `anyOf`, `not`, and three more forms.
No expressions.

- **Paths cross references:** on `target` and `input`, `account.agreement.status`
  follows each reference to its record. At most 3 crossings, and a `many`
  reference only as the last segment. A missing record makes the predicate
  unreadable, so it does not hold.

- **Group:** `{ "group": "editors" }`, or with `"principal": "actingFor"` to test
  the person or organization an agent acts for. Groups are defined only in the
  organization access document.
- **Path reference:** a predicate's `value` may read another path instead of a
  literal: `{ "subject": "actor", "path": "id", "op": "neq", "value": {
  "subject": "target", "path": "requestedBy" } }` (separation of duties).
  `principal` is allowed on an `actor` reference.
- **Relation:** `{ "related": "commerce/shopper-places-order", "from": {
  "subject": "actor" }, "to": { "subject": "target" } }` holds when that
  structure relationship connects the two. Omit `path` for the bare subject.
- **Who the actor is:** the actor is a sign-in (`user_…`) or an agent
  credential, and a record stores an instance id such as `tim`. To connect
  them, mark the attribute that holds a person's sign-in `principal: true` on
  a `string` attribute: `{ "name": "signIn", "type": "string", "principal":
  true }`. A relation that reads the bare actor then reads the records whose
  principal attribute holds the caller's sign-in, and so does
  `"principal": "actingFor"` for an agent's person. Without a principal
  attribute, the relation compares the stored id with the actor's own `id`,
  which a sign-in never matches. Ask the person where sign-ins are kept.

### Defaults

`"defaults": [{ "default": "allow" }, { "target": "distribution/title",
"default": "deny" }]` says what happens to a request no policy governs. The
deepest declared default that contains the request applies. A new workspace
declares `deny`; a workspace that ran before defaults existed declares `allow`.

### What a person sees: key, within, and a policy's description

A record shows up as a card. Three things in DNA decide what that card says.

- **`key: true`** on an attribute (structure) marks a fact that identifies a
  record at a glance: an order's `amount` and `shopper`, a loan's `amount`,
  `borrower` and `home`. Mark as many as are true. A card shows the first
  three, in the order you declared them, so put the most telling first. Never
  mark a `state` attribute: the card shows the status anyway.
- **`within`** on a workflow state that is not final says how long the work
  there should take, counted from when the record entered the state. The card
  then says "due in 1 day" or "overdue by 3 hours". Write an ISO 8601 duration
  in calendar time: `P1W`, `P2D`, `PT4H`, `PT30M`, `P1DT12H`. Months, years and
  business days are not allowed. Use a number the business really works to (a
  legal deadline, a promised turnaround), and ask when there is none. Leave it
  off a long-lived state such as `production`, and never put it on a final
  state. `within` only labels: it moves no record and escalates to nobody.
- **A policy's `description`** is shown to the person the policy refuses, in
  the refusal and in a record's list of what they cannot do. Write it for that
  person: what they cannot do and why, in their terms ("Refunds above 500 need
  the customer-care lead's approval."). Keep internal reasoning and other
  people's names out of it.

A page reads the same words out. It shows an Action's `description` when it asks
a person to confirm or fill in that Action, an input's `description` under its
field, and the descriptions of the policies that guard an Action as its help.
Write all three for the person at the screen, not for another author.

## Access (`access/v1`, experimental)

Two homes, each with its own document, named by `home`:

```json
{
  "dna": "access/v1",
  "id": "organization-access",
  "name": "Organization access",
  "description": "Our groups and organization-wide guardrails.",
  "home": "organization",
  "groups": [
    { "id": "editors", "description": "Editorial staff.",
      "when": { "subject": "actor", "path": "memberships", "op": "in", "value": ["editorial"] } }
  ],
  "defaults": [{ "default": "deny" }],
  "policies": [
    { "id": "no-agent-administers", "description": "Agents never change policies.",
      "actions": ["administer"],
      "when": { "subject": "actor", "path": "kind", "op": "eq", "value": "agent" },
      "effect": { "effect": "deny" } }
  ]
}
```

- `home: "organization"` holds `groups`, `policies` and `defaults`.
- `home: "workspace"` holds `policies` and `defaults`, never `groups`.
- A domain's own policies and defaults go in its behaviour document. A policy
  lives in the document whose home contains its target.

A group is a reusable condition over a principal; `{ "group": "editors" }` is the
same as writing its condition in place. Ask who is in each group — do not guess
the attribute it reads. A Workspace may not store access documents or enforce
these policies yet: draft them, and say so when the person asks to save.

## View (`view/v1`, experimental)

A view is a layout of records that a person uses again and again, such as the
weekly shopping form. It holds no data and no business rule. Write it once,
save it like a domain, and draw it with `design-read`. Do not rebuild the same form
by hand each time.

```json
{
  "dna": "view/v1",
  "id": "weekly-shop",
  "name": "Weekly shop",
  "domain": "kitchen",
  "params": [{ "name": "weekOf", "type": "date" }],
  "layout": "form-table",
  "sections": [
    { "id": "meals", "label": "Meals",
      "source": { "entity": "planned-meal", "as": "day",
        "where": [{ "path": "weekPlan.weekOf", "value": { "param": "weekOf" } }],
        "via": [{ "attribute": "meal" },
                { "entity": "recipe-line", "by": "meal", "as": "line" },
                { "attribute": "item" }] },
      "groupBy": "day.day",
      "defaults": { "count": { "path": "line.quantity" } } },
    { "id": "additional", "label": "Additional items",
      "source": { "entity": "item", "where": [{ "path": "isStaple", "value": true }] },
      "groupBy": "category", "sort": [{ "path": "name" }] }
  ],
  "columns": [
    { "id": "item", "label": "Item", "path": "name" },
    { "id": "store", "label": "Store", "path": "preferredStore", "widget": "select", "editable": true },
    { "id": "count", "label": "Count", "type": "number", "widget": "stepper", "editable": true, "default": 0, "min": 0 }
  ],
  "styles": [{ "column": "count", "value": 0, "style": "muted", "scope": "row" }]
}
```

- A section's `source` reads the records of `entity` that meet each `where`
  test, then walks `via`: `{ "attribute" }` follows a reference forward, and
  `{ "entity", "by" }` walks back to the records whose `by` refers to the
  current one. The rows are the records the last step reaches.
- Each step's `as` names its record. A path whose first segment is such a name
  reads that record (`line.quantity`); any other path reads the row.
- A column with `path` takes its type and options from the model: an enum
  gives a select its values, and a reference gives the records of its entity.
  A column without `path` is an input and gives its own `type`.
- `defaults` on a section overrides a column's `default` for its rows. A
  default may be `{ "cases": [{ "when": [tests], "value": … }, { "value": … }] }`:
  the first case whose tests hold, such as 0 for a line taken from stock.
- A `groupBy` path that starts at an earlier name (`day.day`) keeps a group
  for each record of that name, also one that reaches no rows. `groupLabel`
  adds values after the group's label (`["day.meal.name"]` gives "Sat — Make
  your own"). `empty` is what a group with no rows says ("Nothing to buy").
- A style with `"scope": "row"` styles the whole row, such as an item held at 0.
- With `layout: "form-table"`, an MCP Apps client draws a form: a select or a
  number for each editable column, and a muted row drawn quieter.
- The `id` may not be `list` or the name of a built-in view, standard or old (`er-diagram`, `sequence`, `erd`, `workflow-state`, …).
- `design-read` with
  `options: { "view": "weekly-shop", "params": { "weekOf": "2026-12-12" } }` returns a Markdown table per group in `rendering`, and the sections, groups,
  rows and column schema in `shape` (kind `form`). It shows only the records
  the caller may read, and needs `run:read` as well as `design:read`.
- `submit` makes the form act: `action` is an Action of the domain's
  behaviour, `target` the record each act is on (often `{ "param": "list" }`),
  `when` the test a row meets to be sent (`count gt 0`), and `input` each
  input, read from the row's cell (`{ "column": "count" }`), its record's id
  (`{ "row": "id" }`) or given. A section's `submitInput` replaces inputs for
  its rows. `design-write` checks the Action and its inputs. Without the target's
  param, the form has no submit.
- The form's submit button calls `run-write` with `batch`: one item per row, each
  decided as if it were sent alone. The same batch works for an agent:
  `run-write({ batch: [{ target, params }, …], envelope })`
  performs up to 100 Actions in one call, in order, and a held or refused item
  does not stop the others. With `mode: "atomic"`, all items commit together:
  if one would be held or refused, nothing is written, no approval is asked
  for, and the result names the item in `batch.aborted`. The form's submit is
  atomic. With `dryRun: true`, the result says what would come of each item.

## Non-negotiables

1. **Ask when the business is ambiguous.** Do not invent entity names, states,
   who may act, or approval rules. Gaps stay open until a person answers.
2. **Code implements; DNA defines.** A rule that changes how the business works
   changes in behaviour (or structure), then every surface inherits it.
3. **No surface hand-writes contracts.** REST paths, MCP tool shapes, and UI
   controls project from Actions — they are not a second source of truth.
4. **`external: true` is serious.** Effects that leave DNA (payment, email,
   webhook) stay refused until a sandbox is claimed; say so when you author them.

## Done when

- Structure names the entities and relationships the work needs, with stable ids.
- Behaviour covers the Actions people and agents must perform, with Operations
  for who acts on what, and Policies for allow / deny / route / approve.
- When access matters, policies name their target, actions and principals,
  groups live in the organization access document, and the default of each
  workspace is stated.
- Open questions are listed explicitly — not silently filled in.
- Documents are ordinary JSON ready for [`dna-sync`](../dna-sync/SKILL.md) **when
  the person asks to save**. This skill never writes them to a server.
- Removals and experiments stay here too, until the person asks to save.
