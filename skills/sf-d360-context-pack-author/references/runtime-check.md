# Runtime check: run an active pack and read what comes back

Compiling proves the Markdown translated. It doesn't prove the pack returns the right data for a real person. A runtime check runs the active pack the way an agent session does and reads each need's result.

## Status: the op exists, but it hasn't been shown to work yet

The Data 360 MCP server exposes the runtime check through two ops (core `AgenticContextPackCollectionResource`, `AgenticContextResource`):

| Step | Op | What it does |
|---|---|---|
| Discovery | `d360_agent_context_pack_list` (`agentApiName`, `limit`, `offset`; keep paging while `hasMore`) | Lists the active packs, and their need names and parameters, that the agent can use at run time |
| Retrieval | `d360_agent_context_get` (`POST /ssot/agentic/contexts`) | Runs the pack for one owner in one conversation and returns one item per need |

So it's wrong to say runtime testing "has no Connect/MCP surface". Both ops are scoped to the agent: a pack is readable only by the agents it's attached to, and an unknown agent, or one with no attachments, sees no packs.

In the December 2026 trial, `d360_agent_context_get` returned "pack doesn't exist" for a pack that was `Active` and attached to the agent. It's not known why. One likely cause is that the call sent the wrong form of agent id:

- On core 264, `agentId` is read as the agent's **API name**. A record ID there wouldn't match any agent, so no pack would be found.
- On core 266, `agentId` must be a Salesforce **record ID**.

Which form the trial sent, and which core version the org ran, weren't recorded. (The same call with a made-up agent id also returned "pack doesn't exist". That's expected, since an unknown agent sees no packs, so it says nothing about whether the op checks the agent.)

**What this means for the skill:**

- **"Runtime verified" can't be reached for now.** No run has yet shown an attached Active pack being found and served. A pack's highest stage is **Active** (and attached, if `sf-d360-ace-agent-manage` attached it and read it back from both sides).
- **Don't treat "pack doesn't exist" as proof the pack or attachment is broken.** It's the open trial issue, and it may just be the wrong agent id form.
- **Say so plainly.** When the user asks whether the pack works for the agent, say: the pack is Active and attached; the runtime-check op exists but hasn't yet been shown to find an attached Active pack, so it can't confirm the pack reaches the agent yet. Don't say there's no way to test it, and don't say it was verified.
- **Discovery still helps.** `d360_agent_context_pack_list` showing the pack for the agent is useful evidence that the attachment is visible at run time. It isn't runtime verification: it doesn't run any need.

Once a re-test on an org, using the correct agent API name, finds and serves an attached Active pack, this skill will be updated so the checks below can mark a pack runtime verified.

## Running it as a diagnostic

Only if the user asks, and only as a diagnostic. Its result doesn't change the pack's stage.

### Before you run it

- **Get the agent API name.** Ask the user for it, or reuse the one from discovery or from `sf-d360-ace-agent-manage`. Don't guess it from the agent's label, and don't use a record ID unless the org asks for one (see [Run it](#run-it)).
- **The pack must be Active and attached to that agent.** Attaching is done by `sf-d360-ace-agent-manage`. Run discovery with the agent API name. If it doesn't list the pack, stop there: report that discovery failed, and don't run retrieval.
- **Confirm the run with the user.** It doesn't change the pack, but it runs the pack's queries against a real person's data. Name the agent, the owner and the parameter values you'll send, and wait for a yes. It hasn't been verified whether a run records anything against the conversation, so use a test conversation, not a live customer one.
- **Use a real owner the user gives you.** `owner.id` is an Individual ID (or a User ID when `owner.type` is Employee). Don't invent one, and don't pick one from the data yourself.
- **Know the expected answer first.** Ask the user what each need should return for that owner, or read it yourself with a direct SQL query (`d360_query_sql`) against the same object. Without an expected answer, a result can't pass.

### Run it

Send `d360_agent_context_get` with:

- `conversationId`: a test conversation.
- `agentId`: the agent API name, the same one discovery used. If the org rejects it as an invalid ID (core 266 expects a record ID), tell the user, then retry once with the agent's record ID from `d360_agent_config_get`, after they agree. Get the exact payload shape from `payload_examples`.
- `owner`: `{ "id": ..., "type": "Individual" }` (or `Employee` with a User ID).
- `contextPack`: `{ "name": ..., "version": ... }`. The name is the one discovery returned. The version is advisory: a stale version is ignored and the active pack is served, so report the version discovery returned, not the one you sent.
- `dataNeeds`: each need to run, with every declared parameter. Values must parse as their type. At most 20 needs, 20 parameters each.
- `latencyBudget`: `Quick` unless the user asks otherwise.

### Read the result

Each pack item has `sourceType: ContextPack`, `dataNeedName` and `status`, plus the returned content. A failed need doesn't fail the whole request, so read every item.

| What you see | What it means |
|---|---|
| "Pack doesn't exist" (or no pack items) for a pack discovery lists, with the agent API name discovery used | The open trial issue. Not proof the pack or attachment is broken. Report it as a platform issue, with the agent API name, pack name and version you sent. |
| `status` Success and the content matches the expected answer | Consistent with the need working for this owner. Not runtime verified yet (see above). |
| `status` Success but the content is empty, or "no records" | **Not a pass.** The need ran and found nothing. It's either correct (the owner really has no data) or a wrong filter. Compare with the expected answer. |
| `status` Failed | The need failed at run time. Report the need and any error text. |
| `status` Trimmed, with `reason` | The content was cut to fit the size budget. Report it as partial. |
| An item with no `status` | Usually a parameter you didn't send, or one that didn't map. Check the need's declared parameters and resend. Don't count it as a pass. |
| A need you sent is missing from the items | Not run. Report it as not run. |

Other known platform gaps (December 2026 source reading; report them, don't work around them):

- A need that runs and finds nothing still returns `Success`, so the status alone can't prove the need works.
- A missing or unmapped parameter can come back as an item with no status, rather than a clear error.

### Negative control

Run at least one call that must **not** return the expected data:

- a different owner who shouldn't see this owner's records, or
- a selector value that matches nothing (for example a made-up order number).

It passes when the content is empty or has none of the first owner's data. If it returns the first owner's data, report a data-isolation failure.

## What "runtime verified" will require

Once a re-test confirms the op finds and serves an attached Active pack, **runtime verified** will mean every one of these held, for the agent, owners and values you tried:

1. Discovery listed the pack for the agent API name.
2. Retrieval, sent with that agent API name, returned an item for every need you sent.
3. Each item's content matched the expected answer, not just its status.
4. The negative control returned nothing it shouldn't.

Until this skill is updated after that re-test, don't use the term for any pack, even if every check above happens to pass.

It won't prove:

- the agent's model uses the context well in a conversation;
- results for other owners or values;
- that a search need's ranking is good;
- access control in general. Search is relevance retrieval, not an access filter.

Report each step as passed, failed or not run, with the agent API name, owner, values and pack version, and end with the pack's real stage: Active (and attached), not runtime verified.
