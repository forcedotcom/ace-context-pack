# Prerequisites and access checklist

Authoring a pack and reviewing it by hand against the grammar in [authoring.md](authoring.md) need nothing — no org, no network, no MCP server. Everything below applies only when the user wants schema read from an org, or native compilation against one. Those run through the **Data 360 MCP server**, never raw `sf`/CLI calls or hand-rolled HTTP. Verify; do not assume or invent.

## The MCP facade is the only transport

All org operations use the Data 360 MCP server's three facade tools. The configured server name varies by client and environment, so use the bare facade names rather than inventing a server prefix:

- **`search`** — discover the context-pack and metadata operations by intent (e.g. "context pack definition", "data spaces", "catalog metadata search", "data model objects", "search index").
- **`payload_examples`** — retrieve the live input schema and any curated example for an underlying `d360_*` operation. Pass the exact operation as its argument.
- **`execute`** — invoke the underlying `d360_*` operation with its parameters.

The MCP server signs every request with its session-bound credentials. This skill therefore never handles tokens, org aliases, instance URLs, or OAuth flows, and never constructs a `/services/data/...` path by hand. Discover the exact `d360_*` operation names at run time with `search`; if an operation this skill expects is not surfaced by `search`/`payload_examples`, treat the capability as unavailable rather than falling back to the CLI.

## First-time setup: get the Data 360 MCP server connected

If the `search` / `payload_examples` / `execute` tools aren't in your session, nothing in the org can be read or changed yet. The connection is set up once per org and user, outside this skill. In an org runtime (coworker, Hive, Agentforce) the server is already connected and bound to the org you're in; skip to step 5.

### Which server

Use the Salesforce-hosted **Data 360** MCP server (server name `data360`):

| Org type | Server URL |
|---|---|
| Production | `https://api.salesforce.com/platform/mcp/v1/data/data360` |
| Sandbox or scratch | `https://api.salesforce.com/platform/mcp/v1/data/sandbox/data360` |

If your org blocks logins from `login.salesforce.com` or `test.salesforce.com`, use the My Domain form of the URL ([Find Your Server URL](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/server-urls.html)).

Other servers won't work, even ones with "Data 360" in the name:

- The **Data 360 Legacy** server is query-only.
- The **Salesforce**, **SObject** and **Headless 360** servers don't expose the `d360_*` ops.
- Internal or local builds of a Data 360 MCP server may lack the context-pack and agent ops.

Step 4 checks you have the right one.

The org needs a Data 360 license and API v66.0 or later. The user you sign in as needs **View Data 360** for reads and **Manage Data 360** for writes. In a production org, hosted MCP servers need usage-based billing; to try them without it, use a sandbox.

Docs: [Hosted MCP Servers guide](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide), [Data 360 MCP Server reference](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/references/reference/data360-mcp.html), [Set Up Your Org](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/setup-overview.html), [Connecting an MCP Client](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/client-connection-overview.html).

### Steps

1. **Activate the server (admin).** In Setup, Quick Find **MCP Servers**. Under **Salesforce servers**, find **Data360** and click **Activate**.
2. **Set up sign-in (admin).** Either:
   - **Register an agent in the Headless Toolkit App.** This is the documented path for new setups: it creates the External Client App for you. Follow [Set Up Your Org](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/setup-overview.html). Copy the consumer key from the registered agent.
   - **Or use an External Client App** (Setup, Quick Find **External Client App Manager**, **New External Client App**). Salesforce marks this path deprecated; existing apps keep working until December 8, 2027. Settings that worked in the December 2026 trial:
     - Distribution State **Local**.
     - **Enable OAuth**, Callback URL `http://localhost:8080/callback` (for Claude Code).
     - Scopes `mcp_api` and `refresh_token, offline_access`.
     - **Issue JWT-based access tokens for named users** and **Require PKCE** checked; **Require secret for Web Server Flow** and **Require secret for Refresh Token Flow** unchecked.
     - After **Create**, copy the **Consumer Key** from **Settings > OAuth Settings**. Viewing it may ask for a verification code sent to the org owner's email, so arrange that in advance.
3. **Add the server to your client and sign in.** For Claude Code, run this in a terminal, not inside a session. The callback port must match the callback URL:

   ```bash
   claude mcp add --transport http --client-id <CONSUMER_KEY> --callback-port 8080 \
     salesforce-data360 https://api.salesforce.com/platform/mcp/v1/data/data360
   ```

   Start a new session, run `/mcp`, select `salesforce-data360`, choose **Authenticate**, and log in to the org in the browser. For Claude.ai, Claude Desktop, Cursor or Postman, follow [Connecting an MCP Client](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/client-connection-overview.html).
4. **Check it's the right server.** The session has exactly three tools from it, `search`, `payload_examples` and `execute`, usually with a client prefix such as `mcp__salesforce-data360__search`. Then run `search({ query: "context pack definition" })`: it must return `d360_context_pack_definition_*` ops. If it returns other tools or none of these ops, you're on a different server; go back to step 3 with the URL above.
5. **Check it reaches the right org.** Run the identity op `d360_tenantlifecycle_details` (see [Which org am I on?](#which-org-am-i-on)) and check `homeOrgId`.

| What you see | What it means | What to do |
|---|---|---|
| No `search` / `payload_examples` / `execute` tools | The server isn't added to this client, or the client wasn't restarted | Step 3, then start a new session |
| Tools with other names, or `search` finds no `d360_context_pack_definition_*` ops | A different MCP server (Legacy, SObject, an internal build) | Re-add the server with the Data 360 URL above |
| The tools exist but every call fails with an auth error | Sign-in expired or never finished | Run `/mcp` and authenticate again; don't switch to the CLI |
| Sign-in fails with a redirect or callback error | The callback URL or port doesn't match the app | Make the app's callback URL and `--callback-port` match |
| `homeOrgId` is a different org | You signed in to the wrong org | Authenticate again against the right org; don't continue on the wrong one |
| "Agentic Context Packs API is not enabled for this tenant" | The context-pack feature isn't on for this org; in the December 2026 trial it needed release 264.13 or later | An org or feature owner enables it; the skill can't |
| `search` works, but another op this skill needs isn't found | The op isn't available in this org or API version | Treat the capability as unavailable and say so |
| A permission error on a specific op | Your user lacks that permission | Ask an admin to grant it; see the table below |

## How to call an operation

The facade takes the operation name as `toolName`. Parameters go in `paramsJson`, which is a **JSON string**, not an object, and must include the op's own top-level key exactly as `payload_examples` shows it.

```javascript
// 1. Find the op by what it does
search({ query: "context pack definition list" })

// 2. Get its input schema and an example
payload_examples({ toolName: "d360_context_pack_definition_list" })

// 3. Run it; paramsJson is a string
execute({ toolName: "d360_tenantlifecycle_details", paramsJson: "{}" })
execute({ toolName: "d360_dataspace_list", paramsJson: "{}" })
```

Always read the shape from `payload_examples` before the first call to an op. If it says a key is required, include it verbatim inside the string.

## Which org am I on?

The identity op is `d360_tenantlifecycle_details`. Its `homeOrgId` is the org the server is bound to. Compare its first 15 characters with the org the user named. You only need this when the user named an org that might not be the one the server is bound to; in an org runtime, just record it.

## What you must have before touching an org

| # | Requirement | How to confirm (through the MCP server) |
|---|---|---|
| 1 | The Data 360 MCP server is connected | The facade tools (`search`/`payload_examples`/`execute`) are available in this session; if not, see [first-time setup](#first-time-setup-get-the-data-360-mcp-server-connected) |
| 2 | You are on the right org | **In-org runtime (coworker/Hive/Agentforce): the MCP binding is the execution org — use it, do not ask the customer to confirm.** Only when the user named a specific org that could differ: run `d360_tenantlifecycle_details`; the first 15 chars of `homeOrgId` match the org the user named |
| 3 | Data Cloud enabled, with the target dataspace and the cited objects/indexes enabled in it | A dataspace-list op returns the dataspace; a data-model-object list/get op shows the objects with `isEnabled: true` |
| 4 | The Agentforce / agentic Context Pack capability enabled for the org (may be Preview) | The context-pack-definition **list** op returns for the target dataspace (not an unavailable/not-found response) |
| 5 | The MCP-bound user holds the permission for the Connect agentic `context-pack-definitions` resource | The context-pack-definition **list** op returns (not a permission error) |

The MCP-bound user — not "the org" in the abstract — must already hold items 3–5. If any is missing, the fix is an org admin granting it (or pointing the MCP server at the right org), not this skill minting access or widening scopes.

**Catalog search is optional, not a prerequisite.** Schema discovery uses the `d360_catalog_metadata_*` operations when the org exposes them and the user is granted them. If `payload_examples` returns no schema for `d360_catalog_metadata_search`, or a call returns `ACCESS_DENIED`, discovery falls back to the paged data-model-object list (see [catalog-search.md](catalog-search.md)). Report the fallback; do not treat it as a blocker.

## On permission-set and license names

This skill deliberately **does not name a permission set or license SKU** for the `context-pack-definitions` resource. There is no public, authoritative name confirmed for it, and a wrong name in a customer doc is worse than none. Do not copy names from the public "Context Service" / "Context Definitions" docs — that is a different Revenue Cloud feature, not this agentic API. Use the read-only probe below as the real test of access; if it fails with a permission error, ask the org's admin which permission set or permission-set license grants this resource, and record what actually worked.

## Read-only prerequisite probe

All reads. Nothing here creates, validates, activates, or associates anything. Run each through `execute` after confirming the exact operation name/shape with `search` and `payload_examples`:

1. **Identity** — `d360_tenantlifecycle_details` (`homeOrgId`). In an in-org runtime the binding is the execution org, so this is just a read to record which org you are on; you do not ask the customer to confirm it. Compare the first 15 chars of the org id only when the user named a specific org that could differ from the binding.
2. **Dataspaces** — a dataspace-list op; confirm the target dataspace is present.
3. **Context-pack definitions** — the context-pack-definition **list** op for the target dataspace; confirm it returns.

A successful list in step 3 is the practical proof the MCP-bound user/org can reach this API, and it is this skill's default read-only preflight before any create.

## Reading a probe result

- **List returns (step 3 succeeds)** — the user/org can reach this API. Proceed (authoring, then optional native compilation).
- **Permission error** — missing permission (item 5). Deliver the hand-checked `.md`; ask the admin for the exact permission set/license; do not retry by re-routing around the MCP tool.
- **Not-found / unavailable on the list op while identity and the dataspace list succeed** — the feature is likely not enabled on this org or not available at this API version (Preview/pilot gating). It is not a Markdown problem and not something you can toggle. State it plainly, deliver the hand-checked `.md` without a native-compilation claim, and point the user to the org/feature owner to enable it.
- **Dataspace missing, or the dataspace list fails** — Data Cloud or the dataspace is not set up (item 3). Fix that first.

## What "Preview availability remains org-dependent" means

The agentic Context Pack API can be gated. An org with Data Cloud and Agentforce may still report the definition endpoints as unavailable (a not-found/not-allowed response surfaced through the MCP tool) if the capability is not switched on for that org or that API version. Enablement is an org/feature-owner action, outside this skill. Never convert a gated unavailable response into "bad Markdown," and never try to reach the feature by hand-constructing Connect paths outside the MCP facade — report it as a prerequisite not yet met.

## Report a failed prerequisite honestly

When a prerequisite is missing, say which one, show the probe result that proved it, and still deliver the value you can: the authored, hand-checked `.md`. Mark native compilation and runtime as not done (per the stage model in the main skill). Do not imply a pack will compile in an org you could not reach.
