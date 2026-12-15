# Validation evidence and limits

The native-compilation evidence below was produced November 10, 2026 Pacific time (November 11 UTC) against native Connect API v68.0 in one explicitly authorized Salesforce org and its isolated demo dataspace. The lifecycle it exercised (create → validate → poll `draftDataNeeds`, no activation) is the one this skill runs through the **Data 360 MCP server** facade. Org identifiers, raw responses and credentials are not bundled with this skill. Re-verify native compilation through the MCP server for new templates, orgs or API versions.

## Scope of this evidence

This is bounded empirical evidence from one org and API version, not proof that arbitrary natural language or every tenant/version is supported. It establishes that packs authored in this skill's house style compile natively; it does not establish runtime retrieval, SQL correctness, or owner isolation (see "Proof boundaries" below). Treat each new org, template or API version as unverified until re-checked through the MCP server.

## Native compilation matrix

Six distinct test drafts were created and validated once each. A final independent read-back checked source, dataspace, draft state, complete need names, and successful needs' parameters and result caps. The same read-after-write discipline applies through the MCP facade's get op.

| Authored test | Result |
|---|---|
| Media subscription lookup | All needs Success |
| Search against a verified catalog index | All needs Success |
| Minimal selected-order status lookup | All needs Success |
| Messages + ConversationSummary | Both needs Success |
| Full order + deliveries | Deliveries Success; order Failed with WAII_ERROR |
| Messages + ConversationSummary + Insights | First two Success; Insights Failed with WAII_NO_SQL |

Four complete packs compiled successfully; two remained partial failures. The full order failure included an upstream HTTP 500 and unstructured-search fallback despite a verified structured source. A separately named smaller order pack compiled, but this does not establish the cause or prove the full requested pack. The full source and failed result were retained. No uncertain write was retried — the same stop-on-uncertainty rule applies to the MCP create/validate ops.

The natural-language `Insights` pattern failed to compile in this run; treat Insights needs as unverified and requiring separate target-version testing.

### ACE pack trial, December 2026

The trial wrote memory needs three ways and compiled each one:

| Memory need written as | Result |
|---|---|
| A sentence ("Return the recent messages in this conversation") | Failed with `WAII_NO_SQL`. It parses as a query need, and the translator finds no table for it. |
| A brace marker (`{summary}`, `{messages}`) | Compiled as `conversationSummary` / `messages` |
| A bare `### messages` / `### conversationSummary` need | Compiled |

Source reading backs this up (cdp-realtime-mgmt-service): the markdown parser turns a `Builtin: <kind>` line into a built-in need with no request, and the compiler turns a `{summary}` / `{messages}` marker into the same built-ins (`BuiltinMarker`). Either path skips SQL translation. The kind is matched in exact case against `conversationSummary`, `messages`, `insights`; an unknown kind is a 400. So this skill writes memory needs as `Builtin:` lines and never as sentences. `insights` stays unverified.

### Compile results, December 2026 trial

| Observation | Detail |
|---|---|
| Same source, different results | One need failed with `WAII_ERROR`, then with `INVALID_PARAM_BINDING`, then compiled, with no source change between runs |
| Compile time | 25 seconds to 3.4 minutes |
| Polling every 5 seconds | About 40 reads for one compile |
| `contextPackModifiedDate` | Unchanged by validate, so it can't show whether results are fresh |

Source reading (cdp-realtime-mgmt-service `ContextPackV2Service.compile`):

- A started compile clears `draftDataNeeds` and returns 202.
- A compile that is already running makes validate return 200 without starting anything.
- A rejected compile restores the previous needs.
- Neither the get response nor a need carries a run id or a compile time.

So this skill decides whether results are fresh from what validate returned, polls every 15–30 seconds after a 20-second wait, and offers one confirmed recompile for a one-off `WAII_ERROR` / `INVALID_PARAM_BINDING`.

### Search need HTTP 500, December 2026 trial

A search need over an index that showed `READY` failed with an HTTP 500. The user couldn't tell whether the index was wrong or the service had failed. Source reading (cdp-realtime-mgmt-service) explains why:

- A search need is a query need whose text names an `*_index__dlm` object. It's found by name pattern only (`DataTypeRouter`). Nothing checks that the index exists, is in the dataspace, or has chunks.
- The translator never throws (`WaiiClient`), so a compile problem is stored as a generic `WAII_*` code on the need, not raised as a 500. None of the codes is specific to indexes.
- So a 500 comes from the service around the compile and doesn't name a need or index.

Live result in the same trial: a search need on an index that **doesn't exist** returned the **same** 500. So the 500 can't tell a wrong index from a service failure, and the skill's own index check is the only way to rule out a wrong name. This is the second recorded 500 on a search need (see the order-pack run above).

The skill now:

- treats search needs as a known issue that can return a 500 even on a ready index;
- requires the six index checks before writing a search need and again before every compile of a pack that has one, and doesn't compile until they pass;
- on a 500 after passing checks, reports a service issue and names the index it confirmed ([search-needs.md](search-needs.md#report-a-500)).

Index-specific errors are a platform gap and need a platform fix. Where the 500 came from in the serve path wasn't traced.

### Runtime check, December 2026 trial

| Call | Result |
|---|---|
| `d360_agent_context_get` for a pack that was `Active` and attached to the agent | "Pack doesn't exist" |
| The same call with an agent id that doesn't exist | The same "pack doesn't exist" answer |

So the op exists (earlier versions of this skill wrongly said runtime testing had no Connect/MCP surface), but the trial didn't show it finding an attached Active pack. The made-up agent id result is expected: an unknown agent sees no packs, so it doesn't show whether the op checks the agent. A likely cause of the first result is the form of agent id sent: on core 264 `agentId` is read as the agent's API name, on 266 it must be a Salesforce record ID. Which form the trial sent, and the org's core version, weren't recorded.

The skill now keeps **Runtime verified** unreachable and reports **Active** (and attached) as the highest stage, saying why. The runtime check can still run as a confirmed diagnostic, sent with the agent API name the user gives (retrying with the record ID only if the org rejects the name), but its result doesn't change the stage ([runtime-check.md](runtime-check.md)).

## Proof boundaries

No test draft was activated or associated. No records, models, streams, search indexes or grants were created by this skill-validation run. Native access is session-bound credentials held by the Data 360 MCP server; this skill mints no grants and accepts no unrelated OAuth approval. Generated SQL was not available in the tested definition projection, so successful compilation does not prove SQL correctness, owner isolation, actual retrieval or Agentforce behavior. Those remain separate runtime tests. The runtime-check op was tried in the December 2026 trial and couldn't confirm an attached Active pack (above), so nothing in this file is runtime evidence and no pack is runtime verified ([runtime-check.md](runtime-check.md)).

Broader org preservation checks detected changes relative to an earlier baseline in five standard-model/mapping responses, four source-stream/DLO configurations and three default Agentic graphs. Their cause was not established by these tests; do not describe the entire org as unchanged. The original Snowflake connection settings and three existing search-index configurations matched their baseline. This observation does not change the pack-only write scope of this skill.

Refresh the target schema and native validation (through the MCP server) for new templates, orgs or API versions. Do not promise that a pack always compiles.
