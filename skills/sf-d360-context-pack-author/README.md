# Data 360 ACE Context Pack Markdown Skill

A customer-facing skill for authoring, reviewing, and (optionally) natively compiling Salesforce ACE Context Pack Markdown (`.md`) from a use case and dataspace schema.

## What This Is

A Context Pack *is* the Markdown document — nothing else. This skill covers:

- **Authoring by hand** against the native parser grammar (house style, need design, parameters/selectors, result caps, built-ins)
- **Evidence grounding**: reading real DMOs, fields, and search indexes through the Data 360 MCP server so needs cite verified names, never invented ones
- **Honest staging**: separating Authored → Reviewed by hand → Native compiled → Active, and never over-claiming. Runtime verified isn't reachable yet: the runtime-check op exists but hasn't yet been shown to find an attached Active pack (the trial may have sent the wrong form of agent id)
- **Lifecycle discipline**: treating create, validate/compile, and activate as distinct, separately-confirmed write stages
- **Managing existing packs**: editing a pack's Markdown in place, cloning a pack into a new definition, and deleting a pack — each its own read-first, separately-confirmed write

There is no generator or linter to run. You write the Markdown and review it against the grammar documented in `references/authoring.md`. The only external dependency is the Data 360 MCP server, and only when you read org schema or compile against an org.

The pack is delivered as **content** — inline in a copyable block by default, or as `rawContent` on an org definition when live testing is requested. It is **not** written to the host's user directories (`~/Documents`, `~/Desktop`, etc.): this skill runs inside an org/agent runtime (e.g. a Hive agent) where those paths are not writable. Write a `.md` file only when the user gives an explicit, writable destination.

## File Structure

```
sf-d360-context-pack-author/
├── SKILL.md                          # Main workflow
├── README.md                         # This file
├── references/
│   ├── authoring.md                  # Native parser grammar, house style, review checklist
│   ├── examples.md                   # Worked packs to adapt
│   ├── catalog-search.md             # Catalog search: find candidate objects/fields/indexes by meaning
│   ├── live-schema-discovery.md      # Read-only org discovery, full-list fallback, field lessons
│   ├── prerequisites.md              # MCP transport, identity, entitlements, Preview gating
│   ├── runtime-check.md              # Runtime check: op exists but results can't be trusted yet; why Runtime verified is unreachable
│   ├── search-needs.md               # Search-index checks before writing a search need; search failure / 500 triage
│   ├── native-validation.md          # Facade create/validate/activate + edit/clone/delete lifecycle, failure classes
│   ├── error-messages.md             # User-facing heading/body for each failed-need code (E1–E10), how to find the real code
│   └── validation.md                 # Dated native-compilation evidence and limits
└── evals/                            # Eval cases + rubric + unmeasured baseline
```

## Quick Start

### 1. Gather the inputs

- The target **dataspace** and the question the agent must answer.
- Whether the user wants a file only (default) or native compilation against an org.

### 2. Ground against schema (when an org is available)

```
Confirm the Data 360 MCP server is connected (setup: references/prerequisites.md, "First-time setup")
In-org (coworker/Hive/Agentforce): the connected org IS the execution org — use it, don't ask the customer to confirm
(Only if the user named a specific org that could differ: d360_tenantlifecycle_details, compare first 15 chars of homeOrgId)
Discover d360_* metadata ops via `search`
Catalog search (d360_catalog_metadata_search) with the use-case wording,
  scoped to SObject / DataModelObject + the pack's dataspace → candidates
Confirm each candidate with d360_dmo_get (isEnabled, dataSpaceName, fields)
Read catalog rules (d360_catalog_metadata_get / _children_list with enrichments)
  and check every need against them; excluded field → allowed alternative or tell the user
Empty / unavailable / denied catalog → fall back to paging the full DMO list
Record exact verified API names
```

MCP not connected? Draft anyway, label schema assumptions outside the Markdown, and report them unverified.

The customer can give the data needs, business definitions, and parameters in plain English if they want; otherwise the skill derives them from the use case and the org schema and proposes them for review.

### 3. Author the Markdown by hand

```
# API_Name
## Purpose
## Data Needs
### need_name            (business-language body, :selectors, Limit:, ordering, no-match)
## Business Definitions  (optional; free-text terms/relationships: what your business words mean)
## Parameters            (optional, last)
```

Start from a worked pack in `references/examples.md`, then review it against the grammar checklist in `references/authoring.md`.

### 4. Optionally compile and activate against the org

```
Preflight (reads only): identity → dataspace → list definitions → find-match-first → confirm name is free
Create ONE draft → read it back → STOP and report the Draft   (this is "save as template only")
Validate/compile → ONLY on explicit confirmation → wait ~20s, then poll get for draftDataNeeds every 15–30s
  (202 = new run, old needs cleared; 200 = a run was already going; error = results are the previous run's)
  (report progress only when it changes; ~10 min cap = in progress, not failed)
  (summary line + per-need table: result, code, reason, fix, limit)
  (one-off WAII_ERROR / INVALID_PARAM_BINDING → offer ONE confirmed recompile)
Activate → ONLY on explicit confirmation → read back contextPackStatus == Active
  (if some needs failed: allowed via a warned, separately-confirmed partial path — warn which
   needs go live returning nothing, require a 2nd explicit yes, refuse if ZERO needs Success,
   report N-of-M live; never present a partial pack as complete)
Then OFFER attachment to an agent (handoff to sf-d360-ace-agent-manage); don't attach here
```

Each stage is a separate, separately-confirmed write; "save as template only" stops at Draft.
A "template" is just a definition — its Category is a Data 360 UI label, never a Connect field.

### 5. Optionally edit, clone, or delete an existing pack

```
Always resolve first: list definitions → pick, or get by name (read the full current state)
Edit   → get current rawContent → apply changes → UPDATE (PUT draft-replace, full body)
         → read back; writes the DRAFT only (re-validate + re-activate to make it live)
Clone  → get source → new unique name (preflight it's free) → CREATE under new name
         → lands Draft, no associations, not Active (no copy op; clone = get-then-create)
Delete → get + show associated agents → detach via sf-d360-ace-agent-manage first
         → confirm destructively (removes ALL versions) → DELETE → verify not-found
```

Edit/clone/delete each start from a read and are separately confirmed; clone never overwrites,
delete is destructive and resolves agent associations first.

## Consult References

- **Grammar / house style / review checklist?** → `references/authoring.md`
- **A complete pack to adapt?** → `references/examples.md`
- **Finding objects/fields/indexes by meaning (catalog search), or respecting catalog rules?** → `references/catalog-search.md`
- **Which org, which endpoints, full-list fallback?** → `references/live-schema-discovery.md`
- **First-time MCP setup, call shape, identity, entitlements, Preview gating?** → `references/prerequisites.md`
- **Writing a search need, or a search need failed / returned 500?** → `references/search-needs.md`
- **Proving an active pack returns the right data (runtime check), and why it can't be proven yet?** → `references/runtime-check.md`
- **Create/validate/activate + edit/clone/delete lifecycle and failure classes?** → `references/native-validation.md`
- **What to tell the user when a need fails (message per error code)?** → `references/error-messages.md`
- **What has actually been verified, and limits?** → `references/validation.md`

## Key Features

### Authoring & Grammar
- One `# <id>` H1, non-empty `## Purpose`, one `## Data Needs` with 1–20 `### ` needs, optional `## Parameters` last
- Need names as unique, API-safe identifiers
- Business-language need bodies (no pseudo-SQL, no raw `__dlm`/`__c` dumps)
- Integer `Limit:` caps (size-style caps like `32 KB` are not honored); explicit ordering for latest/top needs
- Built-in memory written as `Builtin: messages` / `Builtin: conversationSummary` lines, never as sentences (a sentence fails with `WAII_NO_SQL`); `insights` is **not** offered as verified

### Evidence Grounding & Honesty
- Object/field/index names come from a real MCP schema read, never invented
- Catalog search finds candidates by meaning (scoped to the pack's dataspace); a Core DMO read confirms each one before it is cited, and an empty search falls back to the full DMO list
- Needs respect the org's catalog rules (admin instructions on objects and fields): an excluded field is replaced by an allowed one, or the rule is surfaced to the user
- Search needs cite a real `*_index__dlm` vector DMO, not a guide doc or a generation failure, and pass the mandatory index checks before writing and before every compile
- Org identity verified before any read; refuses to read the wrong org "to be useful"
- Stages reported separately; a native claim requires a terminal read with every need `Success`

### Lifecycle Discipline
- Create, validate/compile, and activate are distinct, separately-confirmed actions
- "Create the pack" creates the Draft and stops — it is not permission to compile
- Create-only authoring: preflight confirms the name is free; never overwrites an existing definition
- Edit/clone/delete start from a read: edit is a PUT draft-replace (doesn't republish), clone is get-then-create under a new unique name, delete removes all versions and resolves agent associations first
- Stop-on-uncertainty: a timeout/5xx after a write stops and reports; mutating calls are never replayed

## MCP Tools

All org operations go through the Data 360 MCP server's three facade tools. Exact
operation names are discovered at run time with `search`; the names below are the
expected ops at authoring time and may surface under equivalent labels. The literal
tool names are prefixed by your server (e.g. `mcp__<server>__execute`); this skill
uses the bare names because the prefix varies by environment.

```javascript
// Every call: toolName = the d360_* op; paramsJson = a JSON *string* that includes the op's
// own top-level key exactly as payload_examples shows it. Read payload_examples first.

// Discover operations and payload shapes at run time
search({ query: "context pack definition" })
payload_examples({ toolName: "d360_context_pack_definition_create" })

// Read-only identity, grounding and preflight
execute({ toolName: "d360_tenantlifecycle_details", paramsJson: "{}" })   // homeOrgId = bound org
execute({ toolName: "d360_dataspace_list", paramsJson: "{}" })
execute({ toolName: "d360_catalog_metadata_search", paramsJson: "<from payload_examples>" })  // query + SObject / DataModelObject / dataSpaces filters
execute({ toolName: "d360_dmo_get", paramsJson: "<from payload_examples>" })                  // confirm isEnabled, dataSpaceName, fields
execute({ toolName: "d360_catalog_metadata_get", paramsJson: "<from payload_examples>" })     // catalog identifier + enrichments: rules to respect
execute({ toolName: "d360_search_index_get", paramsJson: "<from payload_examples>" })         // search needs: see references/search-needs.md
execute({ toolName: "d360_context_pack_definition_list", paramsJson: "<from payload_examples>" })
execute({ toolName: "d360_context_pack_definition_get", paramsJson: "<from payload_examples>" })

// Create / validate / activate (each a separately-confirmed stage)
execute({ toolName: "d360_context_pack_definition_create", paramsJson: "<from payload_examples>" })   // name, label, dataspaceName, rawContentType "Markdown", rawContent
execute({ toolName: "d360_context_pack_definition_validate", paramsJson: "<from payload_examples>" }) // 202 = new compile, 200 = one already running
execute({ toolName: "d360_context_pack_definition_activate", paramsJson: "<from payload_examples>" })

// Edit / clone / delete an existing pack (each a separately-confirmed write)
execute({ toolName: "d360_context_pack_definition_update", paramsJson: "<from payload_examples>" })   // full rawContent (PUT draft-replace)
// clone = get the source, then create under a new unique name (no copy op)
execute({ toolName: "d360_context_pack_definition_delete", paramsJson: "<from payload_examples>" })   // removes ALL versions

// Runtime check (diagnostic only, through sf-d360-ace-agent-manage): results aren't proof yet; see references/runtime-check.md
execute({ toolName: "d360_agent_context_pack_list", paramsJson: "<from payload_examples>" })
execute({ toolName: "d360_agent_context_get", paramsJson: "<from payload_examples>" })
```

Use the Salesforce-hosted **Data 360** MCP server:
`https://api.salesforce.com/platform/mcp/v1/data/data360` (sandbox or scratch:
`https://api.salesforce.com/platform/mcp/v1/data/sandbox/data360`). Other servers, including
the Data 360 Legacy server and internal builds, don't have the context-pack ops. Setup
(activating the server, sign-in, adding it to Claude Code, checking it's the right server and
org) is in `references/prerequisites.md` under "First-time setup", with links to the
[Hosted MCP Servers guide](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide).

The legacy `d360_context_pack_*` ops (`upsert`, `generate`, `recompile`, `delete`) act on the
older `context-packs` resource, not the versioned definition lifecycle — prefer the
`*_definition_*` ops above and do not mix the two generations.

## Compatibility

- **API version:** Connect v68.0 (native compilation evidence recorded against v68.0).
- **Authoring & review:** need nothing from an org — done by hand against the grammar in `references/`. No local scripts or external tools are required.
- **Org reads & native compilation:** require the Data 360 MCP server (its `search` / `payload_examples` / `execute` tools), connected and bound to the intended org. The MCP server signs requests with session-bound credentials, so this skill never handles tokens, org aliases, or instance URLs.
- **Preview gating:** the context-pack-definition capability may be Preview/pilot-gated. An org with Data Cloud and Agentforce can still report the definition endpoints as unavailable. Treat the read-only list probe as the real test of access.

## Validation & Evals

- `references/validation.md` records the dated, bounded native-compilation evidence (one org, v68.0) and its proof boundaries. It establishes that house-style packs compile natively; it does **not** establish runtime retrieval, SQL correctness, or owner isolation.
- `evals/` contains 27 tiered cases (golden_path 6 / edge_case 14 / destructive 7), a rubric with a 7.0/10 ship gate, and a baseline marked **unmeasured** (no fabricated scores). Cases 1–6, 12, 21–25 and 27 run without an org; the rest require the Data 360 MCP server bound to a provisioned org (see `evals/env-prereqs.yaml`).

## Troubleshooting

**List op returns a permission error**
- The MCP-bound user lacks the `context-pack-definitions` permission. Stop before any write; ask the org admin for the required permission. Deliver the hand-checked `.md`.

**List op reports unavailable/not-found while identity and dataspace succeed**
- The feature is not enabled on this org/version (Preview/pilot gating). Report it plainly and deliver the hand-checked `.md` with no native claim. Do not re-route around the MCP tool.

**A need fails with `WAII_ERROR` / `WAII_NO_SQL`**
- If it is a memory need written as a sentence, rewrite it as a `Builtin:` line (`Builtin: messages`, `Builtin: conversationSummary`).
- Otherwise it can be a one-off failure or a service/catalog problem, not necessarily the Markdown. Check that the cited sources and fields exist and are enabled. If nothing points to a cause, offer one confirmed recompile; the same source has failed and then passed on a later run. If it fails again, diagnose one need at a time in separate drafts.
- An error code alone never proves the data is missing. Check the live schema before switching the need to another source.

**A search need fails, returns HTTP 500, or won't retrieve**
- Known issue: a search need can fail with HTTP 500 even on a ready index, and a missing index returns the same 500.
- So the six index checks in `references/search-needs.md` are mandatory, before writing the need and before every compile: in the pack's dataspace, ready, vector or hybrid, exact `*_index__dlm` name, expected source DMO, chunk count > 0. `READY` alone isn't enough.
- On a 500: read the current state and don't replay the write. If the checks passed, report a service issue and name the index you confirmed.
- Search is relevance retrieval, not an access-control filter.

**What to show the user for a failed need**
- Use the heading and body for its code from `references/error-messages.md` (E1 `WAII_NO_SQL` … E10 any other code), with the need name and dataspace filled in, and keep the server's reason as details.
- The API returns `ROUTING_FAILED` / `INVALID_RETRIEVAL_SPEC` as `WAII_ERROR`, `UNSTRUCTURED_SERVE_NOT_IMPLEMENTED` as `WAII_NO_SQL`, and `INVALID_PARAM_BINDING` with no code; read the reason to pick the right message.

See `references/native-validation.md` for the full failure-class catalog.

## Support

- **Main workflow:** see `SKILL.md`
- **Grammar / house style:** see `references/authoring.md`
- **Worked packs:** see `references/examples.md`
- **Org discovery:** see `references/live-schema-discovery.md`
- **Prerequisites & gating:** see `references/prerequisites.md`

## License

Provided for use with Salesforce Data 360 products.
