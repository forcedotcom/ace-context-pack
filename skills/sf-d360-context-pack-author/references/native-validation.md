# Native compilation without conflating it with runtime

Run the whole native lifecycle through the **Data 360 MCP server** — its `search` / `payload_examples` / `execute` facade — never the Salesforce CLI (no sf-api-request calls) or hand-rolled HTTP. The MCP server owns credentials and org binding; this skill only needs the server connected to the correct org (verified per [prerequisites.md](prerequisites.md)) and the explicit dataspace.

## The verified Connect lifecycle, as MCP operations

The underlying Connect lifecycle (for reference — you invoke each through the facade, not by building the path yourself) is:

- Create: a context-pack-definition **create** op carrying `name`, `label`, `dataspaceName`, `rawContentType: "Markdown"`, `rawContent`, and, **only when the live create schema has the field**, a single **Profile DMO** (Individual / User / Unified Individual; singular, distinct from an agent's plural `profileDmos`). Check the create schema with `payload_examples` first: when it has a profile-DMO field, the Profile DMO is required and set by that exact field name; when it does not, leave it off and ignore it everywhere (see [Profile DMO](../SKILL.md#profile-dmo)). Do not hardcode a key.
- Read: a context-pack-definition **list** op, or a **get** op by name/id for the target dataspace.
- Validate: a context-pack-definition **validate** op for the target dataspace, then poll the **get** op for `draftDataNeeds`.
- Activate: a separate **activate** op that moves the definition from `Draft` to `Active`; read the definition back and confirm `contextPackStatus == "Active"`.
- Edit: a context-pack-definition **update** op that replaces an existing definition's draft source; read the definition back to confirm the stored source.
- Delete: a context-pack-definition **delete** op that removes all versions of a definition; verify absence with a get.
- Clone: there is **no copy op** — it is a **get** of the source pack followed by a **create** under a new name.

These paths were verified by live test against Connect API v68.0 on November 10, 2026. An older `context-packs` path exists in some material; at v68 it returned 405 while the `context-pack-definitions` lifecycle above succeeded — so the definition lifecycle is the one the Data 360 tools map to. Preview availability remains org-dependent.

### Op → Connect REST contract

Op names are the v264 generation surfaced through the facade; match on **capability**, not an exact string, and discover the live name with `search`. Underlying REST paths are relative to `/services/data/v{version}/ssot/agentic`, recorded for grounding only — you invoke each through the facade, never by building the path.

| Capability | Expected op | REST method + path | Role |
|---|---|---|---|
| List definitions | `d360_context_pack_definition_list` | GET `/context-pack-definitions?limit=&offset=&dataspaceName=` | read |
| Get one definition | `d360_context_pack_definition_get` | GET `/context-pack-definitions/{contextPackIdOrName}?dataSpaceName=` | read |
| Create definition | `d360_context_pack_definition_create` | POST `/context-packs` | write |
| Edit definition (replace draft) | `d360_context_pack_definition_update` | PUT `/context-pack-definitions/{contextPackIdOrName}` | write |
| Validate definition | `d360_context_pack_definition_validate` | POST `/context-packs/{contextPackIdOrName}/actions/validate` | write |
| Activate definition | `d360_context_pack_definition_activate` | POST `/context-packs/{contextPackIdOrName}/actions/activate` | write |
| Delete definition | `d360_context_pack_definition_delete` | DELETE `/context-pack-definitions/{contextPackIdOrName}` | write (destructive) |

Path notes (true of the underlying REST, surfaced through the facade):

- **The Profile DMO depends on the live create schema.** Read the create op's input schema with `payload_examples`. If it has a profile-DMO field, the create (and clone) body carries exactly one Profile DMO (Individual / User / Unified Individual), set by that field name, and it must exist and be enabled in the pack's `dataspaceName`. If it has no such field (as on the orgs tested so far), send none, don't ask the user for one, and leave it out of the confirmation and read-back. It is **singular** here, unlike the agent-registration `configuration.profileDmos` **array** in `sf-d360-ace-agent-manage`; do not conflate the two. This skill does not hardcode the key because it cannot confirm one across org/version.
- **Clone has no op of its own** — call `d360_context_pack_definition_get` on the source, then `d360_context_pack_definition_create` with a new unique `name`. The create is the same op authoring uses; the clone lands as a `Draft` and copies neither active state nor agent associations.
- **Edit (`update`) is a draft replace (PUT)**, not a partial patch: it overwrites the definition's draft source with the body, so send the full `rawContent`. It writes the draft only — an `Active` pack keeps serving its published version until it is re-validated and re-activated.
- **Delete removes all versions** of the definition and cannot be undone; resolve agent associations first (the association op lives in `sf-d360-ace-agent-manage`). If the discovered delete schema exposes only an id/name and no data space, do not assume it can target another space — confirm the scope.
- The legacy `d360_context_pack_*` ops (`d360_context_pack_upsert`, `d360_context_pack_delete`, `d360_context_pack_generate`, `d360_context_pack_recompile`) act on the **legacy** `context-packs` resource, not the versioned definition lifecycle. Prefer the `*_definition_*` ops; do not mix the two generations.

Discover the exact `d360_*` operation names and their payload shapes with `search` and `payload_examples` at run time. Do not hardcode an operation name or payload this skill cannot confirm against the live facade, and do not fall back to the CLI if an operation is missing — treat it as unavailable and report that.

## Procedure (facade only)

**Each write stage is a separate, separately-confirmed action.** Create, validate/compile, and activate are distinct user requests. Creating a draft does **not** authorize compiling it, and compiling does not authorize activating it — confirm the activate step as its own write even inside a "create and activate" request. Do not chain stages in one turn unless the user explicitly asked for the combined action. Default behavior for "create the context pack" (or "save it as a template") is: do the preflight, create the Draft, report it, and **stop** — a Draft definition is the save-as-template-only deliverable.

1. **Preflight — reads only.** Identity op `d360_tenantlifecycle_details` (`homeOrgId`) → confirm the MCP-bound org matches the org the user named (first 15 chars of the org id). Dataspace-list op → confirm the dataspace; when the org has more than one and it is not already settled from authoring, present the list and let the user pick rather than assuming `default`. Context-pack-definition **list** op for that dataspace → confirm reachability. Then a **get** by the intended pack name → confirm it does **not** already exist. This skill is create-only: it never overwrites an existing definition.
2. **Create once, then stop.** `execute` the create op with `{ name, label, dataspaceName, <profileDmo when supported>, rawContentType: "Markdown", rawContent }` — the Profile DMO is required when the create schema `payload_examples` returns has the field, and left off when it doesn't. Read the result back and confirm: the name, the dataspace, the Profile DMO (when supported), `rawContentType == "Markdown"`, draft state, and that the stored source equals what you submitted. Report the created Draft (id, name, dataspace, state) and stop here. Do **not** continue to validate unless the user explicitly asked to create *and* compile together.
3. **Validate — only on explicit confirmation.** Validation/compilation is a separate step: it can be slow and it is where per-need failures appear, so confirm with the user before running it unless they already asked. **If the pack has a search need, re-run the six index checks in [search-needs.md](search-needs.md) first and don't validate until they all pass.** Keep the results; they're what you report if the compile returns a 500. When confirmed, `execute` the validate op for the dataspace. Acceptance (a 202-class response surfaced by the tool) is **not** success.
4. **Poll reads until terminal.** After validate returns, poll the **get** op for `draftDataNeeds` as described in [Poll and read compile results](#poll-and-read-compile-results). The get is read-only and safe to repeat. Keep reading until **every** expected need is terminal, or until the 10-minute cap.
   - **On each read, re-confirm the readback source still matches** the submitted Markdown.
   - **Terminal success** requires every expected need name present with `Success`, each successful need's referenced parameters still declared, and every explicit authored cap (`Limit:`) matching the need's `maxItems`.
5. **Activate — only on explicit confirmation.** Activation makes the pack usable by agents at runtime; it is the go-live step. Prefer activating only when every need compiled `Success`. A pack with some failed needs **may** still be activated, but only through the warned, separately-confirmed partial-activation path in SKILL.md step 4: name each failed need and its consequence (it goes live returning nothing), require a second explicit yes to go live with those failures, refuse if **zero** needs compiled `Success`, and report that the pack is `Active` with N of M needs live. When confirmed, `execute` the activate op, then **read the definition back** and confirm `contextPackStatus == "Active"` — a facade-accepted activate response is not proof. Discover the exact `d360_*` activate op name and payload with `search`/`payload_examples`; do not hardcode one. Never trigger activation implicitly, and never present a partial activation as a complete pack.
6. **Offer attachment, don't do it.** Once `Active`, attaching the pack to an agent belongs to `sf-d360-ace-agent-manage`. Offer that handoff; do not associate agents from this skill.

## Poll and read compile results

Compile results come back asynchronously, and in the December 2026 trial they were hard to trust: the same source failed with `WAII_ERROR`, then `INVALID_PARAM_BINDING`, then compiled on a third run, and compiles took from 25 seconds to 3.4 minutes. Polling every 5 seconds meant about 40 reads for one compile. These rules keep the reads few and the results honest.

### What the server does (cdp-realtime-mgmt-service `ContextPackV2Service`)

- **Starting a compile clears the draft needs.** When validate starts a compile, the server sets `draftDataNeeds` to empty before the work runs. A read during the compile never returns needs from the previous run. When the compile finishes, the server writes the new needs in one step.
- **Only one compile runs at a time.** If one is already running, validate starts nothing and returns **200**. A new compile returns **202**. Neither response has a body.
- **A rejected compile restores the old needs.** If the compile queue is full, validate fails and the previous run's needs are put back.
- **A compile claim expires after 15 minutes.** After that, a stuck compile no longer blocks a new one.
- **Neither the get response nor a need has a run id or a compile timestamp.** `contextPackModifiedDate` doesn't change on validate, so don't use it to judge whether results are fresh. A need's only status is `contextPackDataNeedStatus`: `Success`, `Translating` or `Failed`. `error` (`code`, `errorCode`, `reason`, `resolutionHint`, `candidates`) is present only when the status is `Failed`.

### Freshness rule

Decide which run the results come from by what validate returned, not by the needs alone:

| Validate returned | Which run the needs you read come from | What to tell the user |
|---|---|---|
| 202 | This run. The server cleared the old needs when the compile started. | Report them as this compile's results once every need is terminal. |
| 200 | A compile that was already running. Your validate started nothing. | Say the results come from that compile, which may have started from an earlier source. If the source changed since then, offer one new validate once it finishes. |
| Error, timeout or rejection (for example, queue full) | The previous run. No new compile ran. | Don't present them as new results. Stop on uncertainty (see below), and read the current state before offering anything. |

Before you validate, note the current need statuses. That way, if validate fails, you can tell the user these are the same results as before.

### Cadence

- Wait about **20 seconds** after validate before the first read.
- Then read every **15–30 seconds**: start at 15 and back off toward 30 while nothing changes.
- An empty `draftDataNeeds` list, or any need still `Translating`, means the compile is still running.
- **Report progress only when it changes**, for example "compiling… 3 of 9 needs back, about 1 minute". Don't post an update on every read, and don't claim results, a failure or a count before a read shows them.
- **Cap: 10 minutes.** If needs are still not terminal, stop and report the pack as **in progress, not complete**. It is not a failure. The compile keeps running on the server and you can resume the poll later. Never turn a timeout into "compiled", "failed" or an activation.

### Presenting results

1. Start with a one-line summary: "7 of 9 needs compiled, 2 failed".
2. Then show a table with one row per need: **need**, **result**, **error code**, **reason**, **suggested fix** (`resolutionHint`), **limit** (`maxItems`). Use the server's `reason` and `resolutionHint` wording, and list `candidates` when present. Never reduce a failure to a bare code.
3. Group the failed needs under the table. For each one, show the standard message for its code from [error-messages.md](error-messages.md) (heading, then body with the need name and dataspace filled in), the server's reason as details, and the next step. Some codes reach you as `WAII_ERROR`, `WAII_NO_SQL` or no code, so find the real one from the reason as that file explains.

### One recompile for a one-off error

`WAII_ERROR` and `INVALID_PARAM_BINDING` can be one-off failures: the same source has passed on a later run. When a need fails with one of these and nothing in the source points to a cause (the sources exist, the parameters are declared and bound):

- Say that this error has been seen to pass on a later run.
- Offer **one** recompile. It is a new validate, so it needs its own confirmation.
- Never recompile without asking, and never more than once for the same source.
- If the need fails again, treat it as a real failure and diagnose it one need at a time in a separately named draft.
- If the second run passes, report that the first run failed and the second compiled, so the user knows the result can vary.

### An error code never proves the data is missing

A compile error says the translator couldn't produce a working query. It doesn't say the org lacks the data. Before telling the user the data isn't there, or switching a need to another source (an Informatica or other external source, a search index, a different object), check the cited objects and fields against the live schema ([live-schema-discovery.md](live-schema-discovery.md)). Only a schema check that shows the object or field is missing supports "the data isn't in this org".

## Edit / clone / delete an existing pack (facade only)

These operate on a definition that already exists, so each begins with a read (list → pick, or get by name) and ends with a read-back. Each is its own separately-confirmed write; none chains into compile, activate, or attach.

### Edit (replace the draft source)

1. **Resolve + get.** List definitions for the dataspace or get the named pack; read its full `rawContent`, `label`, `dataspaceName`, and `contextPackStatus`.
2. **Edit from current source.** Start from the fetched `rawContent`, apply only the requested changes, and review against the grammar in [authoring.md](authoring.md). Confirm the diff.
3. **Update once.** `execute` `d360_context_pack_definition_update` by name/id with the full new `rawContent` (and `label` if changed). It is a **PUT draft-replace** — send the whole body; a partial body discards what you omit. Keep `name` and `dataspaceName` unchanged (edit never renames or moves a pack).
4. **Read back + stop.** Get the definition and confirm the stored source matches what you submitted. The update writes the **draft** only; it does not republish. If the user wants it live, validate and activate as the separate confirmed steps above — do not auto-activate an edit.

### Clone (get source → create new)

1. **Get the source** pack; read `rawContent`, `label`, `dataspaceName`, and its **Profile DMO** when supported.
2. **New identity, preflight free.** Ask for the new `name` (required, unique) and `label`; get by the new name to confirm it does not already exist — clone is still create-only and never overwrites. Default to the source's dataspace (**and Profile DMO**, when supported); if cloning into a different dataspace, warn that the needs (**and the Profile DMO**, when supported) re-ground against that space's schema and must be re-verified (re-pick the Profile DMO from the target dataspace).
3. **Carry source forward.** Reuse the fetched `rawContent` (update the `# API_Name` H1 and any in-body references to the new name), carry the **Profile DMO** forward when supported (re-picked from the target dataspace on a cross-dataspace clone); review against the grammar.
4. **Create once.** `execute` `d360_context_pack_definition_create` with `{ name, label, dataspaceName, <profileDmo when supported>, rawContentType: "Markdown", rawContent }` — the same create op and the same Profile DMO rule as authoring. The clone lands `Draft` with **no** associations and **not** `Active`.
5. **Read back + stop.** Confirm the new Draft (id, name, dataspace, Draft state). Do not compile/activate/attach unless explicitly asked.

### Delete (remove all versions)

1. **Resolve + get.** Show name, dataspace, status, and `associatedAgents[]`.
2. **Resolve associations first.** If agents use the pack, detach them via `sf-d360-ace-agent-manage` (it owns the association replace op) before deleting, so no agent is left referencing a missing pack. Surface the affected agents; do not silently delete over live associations.
3. **Confirm destructively.** State plainly that delete removes **all versions** and cannot be undone, and list the affected agents. Only an explicit yes proceeds.
4. **Delete once.** `execute` `d360_context_pack_definition_delete` by the exact resolved name/id — never a broad name match.
5. **Verify absence.** Get by name; a not-found result is success. An accepted delete response alone is not proof.

## Stop-on-uncertainty rules

The create, update (edit), validate, activate, and delete ops are each submitted **once**. If a mutating call returns an uncertain outcome — a timeout, a lost/empty response, a 5xx-class error (including authorization-worded 5xx) surfaced by the tool — **stop and report it**. For a 500 on a pack with a search need, report it as described in [search-needs.md](search-needs.md#report-a-500). The server may have saved the change, so do not replay the write to "retry": a replayed create (or clone) can leave a duplicate, a replayed update can clobber a concurrent edit, and a replayed delete can hit the wrong state. Inspect the true current state with a read first. A poll-only **get** can be resumed after confirming current source/state; read-after-write is the authority, not an accepted response code alone.

## Interpretation

- **Create accepted:** verify source, dataspace and draft state. It does not imply built-in-only, Active, or successful compilation.
- **Validate accepted (202):** a new compile started, and the server cleared the old needs. Empty needs, `Translating`, and a poll timeout are not successful compilation. **Validate 200:** a compile was already running, and this call started nothing.
- **Success:** all expected names present with `Success`, each need's referenced parameters still declared, and explicit authored caps matching `maxItems`. Review generated SQL and actual bindings whenever the API exposes them. Parameter-name presence does not prove a predicate or access policy. If SQL is unavailable, say so.
- **Failed:** report each need with its standard message ([error-messages.md](error-messages.md)), its error code, `reason` and `resolutionHint`. A WAII/query-generation error can be a one-off failure or a service/catalog problem. Check sources before changing Markdown. An error code alone never proves the data is missing, and a search fallback doesn't mean the task should become unstructured search.
- **Not-found / not-allowed / bad-payload (surfaced by the tool):** inspect the specific response. Do not universalize these into "nothing saved," "feature disabled," or "bad Markdown." A not-found can mean an absent definition, an unavailable endpoint, the wrong dataspace, or routing.

## Troubleshooting

Symptom → likely cause → action. Confirm the actual response and state before acting; these are starting points, not verdicts.

| Symptom | Likely cause | Action |
|---|---|---|
| List op returns a permission error | MCP-bound user lacks the `context-pack-definitions` permission | Stop before any write. Ask the org admin for the required permission (see [prerequisites.md](prerequisites.md)); deliver the hand-checked `.md`. |
| List op reports unavailable/not-found while identity and the dataspace list succeed | Feature not enabled on this org/version (Preview/pilot gating) | Report "feature not enabled on this org/version." Do not re-route around the MCP tool. Deliver the hand-checked `.md`, no native claim. |
| Create op reports a 405-class error | The tool routed to the old `context-packs` path | Confirm the correct create op with `search`/`payload_examples`; use the `context-pack-definitions` lifecycle. |
| Dataspace list fails, or dataspace not listed | Data Cloud/dataspace not set up, or wrong dataspace name | Fix the dataspace prerequisite; re-confirm the exact `dataspaceName`. |
| Need `Failed` with `WAII_ERROR` / query-generation error | Often a one-off service failure. Can also be a catalog problem or a query shape the translator doesn't support. Not necessarily the Markdown | Check the cited sources and fields exist and are enabled. If nothing in the source points to a cause, offer one confirmed recompile ([One recompile for a one-off error](#one-recompile-for-a-one-off-error)). If it fails again, diagnose one need at a time in separate drafts. Never treat the code as proof the data is missing. |
| Need `Failed` with `INVALID_PARAM_BINDING` (the API returns no code for it; the reason says a declared filter parameter could not be bound) | A parameter the need uses isn't declared or can't be bound. Has also failed once and then passed on a later run with the same source | Check every parameter the need references is declared in `## Parameters` with a matching name and type. If it is, offer one confirmed recompile. If it fails again, fix the binding. |
| Need `Failed` with `WAII_NO_SQL` | Translator produced no SQL for that need. Seen with memory needs written as sentences, and with `Insights` wording | If it is a memory need, rewrite it as `Builtin: messages` / `Builtin: conversationSummary` and recompile. Otherwise treat that need as unverified on this org/version and test it separately. Do not claim it compiled. |
| Need `Failed` with `WAII_ERROR` or `WAII_NO_SQL`, and the reason doesn't match the generic translation text | The API maps newer codes onto these two: `ROUTING_FAILED` and `INVALID_RETRIEVAL_SPEC` arrive as `WAII_ERROR`; `UNSTRUCTURED_SERVE_NOT_IMPLEMENTED`, `KG_COMPILATION_NOT_IMPLEMENTED` and `INSIGHTS_SERVE_NOT_IMPLEMENTED` arrive as `WAII_NO_SQL` | Read the reason to find the real code ([error-messages.md](error-messages.md#finding-the-right-code)) and follow that row: rewrite an empty or unclear need (`ROUTING_FAILED`), set up a search index or read a table instead (`INVALID_RETRIEVAL_SPEC`), or describe a table or object instead of documents (`UNSTRUCTURED_SERVE_NOT_IMPLEMENTED`). Don't offer a recompile for the not-supported codes; it can't succeed. |
| Search need `Failed`, or validate/get returns HTTP 500 on a pack with a search need | Known issue: search needs can return a 500 even on a ready index, and a missing index returns the same 500. Otherwise a wrong, empty or non-vector index shows up as a generic code | Never replay a write on a 500. If the index checks in [search-needs.md](search-needs.md) passed before the compile, report a service issue and name the index you confirmed. If they didn't run, run them before concluding either way. |
| Structured need falls back to unstructured search | Translator could not ground the structured source | Re-verify the source is a real, enabled structured object; a fallback does not mean the task should become search. |
| Validate accepted then needs stay empty / `Translating` past the timeout | Async validation still running, or stalled | Not success. Resume poll-only reads after confirming current source/state; do not resubmit the validate call. |
| Validate returned 200, or errored, and the needs look the same as before | No new compile started. A 200 means one was already running. An error means nothing ran and the previous needs remain | Don't report them as new results. See the [freshness rule](#freshness-rule). |
| The same source compiles differently on different runs | One-off translator failures | Report each run's result honestly. Offer at most one recompile per source, and say that results can vary. |
| Readback source differs from submitted source | Source changed between write and read, or a concurrent edit | Stop and reconcile; do not replay the write. |
| Mutating call ended uncertainly (timeout, 5xx, lost response) | The server may have saved a revision before the error | Inspect current native state through a read op first. Never replay the create/update/validate/delete to force a retry. |
| `maxItems` differs from the authored `Limit:` | The platform adjusted or capped the value | Report the discrepancy; do not silently accept it as the requested cap. |
| Edit (`update`) "succeeded" but the pack still serves the old content | Update writes the **draft**; an `Active` pack keeps serving its published version | Expected — editing does not republish. Validate and activate as separate confirmed steps to make the edit live. |
| Clone name collides (409 / DUPLICATE on create) | A definition with the new name already exists in that dataspace | Preflight a get by the new name before creating; choose a unique name. Clone never overwrites. |
| Clone compiles in the source dataspace but needs fail in the target | Cloned into a different dataspace whose schema lacks the cited objects/fields/indexes | Re-ground the needs against the target dataspace schema; a cross-space clone is not verified until re-validated there. |
| Delete reports still-attached agents, or agents reference a missing pack after delete | Agent associations were not resolved before deletion | Detach via `sf-d360-ace-agent-manage` first, then delete. Resolve dependencies before a destructive write. |
| Delete returns not-found | The pack is already gone, or the id/name/scope was wrong | A not-found on verify is success. Otherwise re-resolve the exact pack; never delete by a broad name match. |

## Why there is no CLI fallback

All org access goes through the Data 360 MCP server, which signs requests with session-bound credentials, so the skill never touches access tokens, the `SF_TEMP_SHOW_SECRETS` flag, or Salesforce CLI org-display output. There is no CLI or raw-HTTP path, and none should be added. If the MCP server is not connected, native compilation is simply unavailable — deliver the hand-checked `.md` and say so, rather than reaching for the CLI.

Activation is in scope (step 5) and is read back as `Active`. Activating a pack is not runtime proof. A runtime-check op exists (`d360_agent_context_get` runs an active, attached pack for one owner), so it's wrong to say runtime testing has no Connect/MCP surface. But in the December 2026 trial it returned "pack doesn't exist" for an Active, attached pack. Why wasn't traced; the call may have sent the wrong form of agent id (core 264 reads `agentId` as the agent API name, 266 as a record ID). Don't treat its results as proof, and don't call a pack runtime verified: the highest stage is Active (and attached). See [runtime-check.md](runtime-check.md). Attaching is done by `sf-d360-ace-agent-manage`. Do not claim protected data isolation from Markdown or from an `Active` status alone. Runtime proof needs real authorized fixtures, generated-query inspection where available, exact agent/owner/dataspace association, advertised pack discovery, positive expected rows and mismatch/missing/injection-like selector controls. Never bypass an unanswered OAuth approval to run these checks.
