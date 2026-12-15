# Read-only org discovery and field lessons

Learned authoring a pack against a live Salesforce org (API v68.0). All operations below are reads, run through the **Data 360 MCP server** (`search` / `payload_examples` / `execute`). Nothing here creates, validates, activates or associates anything. Discover the exact `d360_*` operation names at run time with `search`; the facade signs requests with session-bound credentials, so you never handle a token, alias, or instance URL.

## Which org you read

- The Data 360 MCP server is bound to one org per session. **When this skill runs inside an org runtime (coworker/Hive/Agentforce), that binding is the execution org — read it directly. Do not ask the customer to name or confirm the org, and do not prompt for an org id.**
- Verify identity explicitly **only** when the user named a specific org that could differ from the binding (e.g. a developer running locally against a chosen sandbox) or when which org is genuinely ambiguous. In that case run the read-only identity op `d360_tenantlifecycle_details` and compare the first 15 characters of its `homeOrgId` with what the user gave — two orgs can differ by only a few trailing characters. If they differ, stop and ask the user to point the MCP server at the right org rather than reading the wrong one.
- Either way, do not trust an alias or a cluster/demo label as evidence of *which* org you are on; the identity op through the MCP server is the authority when you need to check.

## Operations that worked (discover exact names via `search`)

| Purpose | MCP operation (family) | Returns |
|---|---|---|
| Dataspaces | dataspace **list** | the dataspaces; match the target by name |
| Existing packs | context-pack-definition **list** | name, dataspace, status, description, associatedAgents |
| Candidate objects, fields and indexes by meaning | `d360_catalog_metadata_search` (scoped by type, subtype and `dataSpaces`); `d360_catalog_metadata_lookup` for an exact known name — see [catalog-search.md](catalog-search.md) | ranked catalog items with `name`, `identifier`, `label`, `description` and an escaped `attributes` JSON (`dataSpaces`, `isEnabled`); candidates only, confirm with a DMO get |
| Declared joins between objects | `d360_catalog_metadata_relationships_get` (depth 1) | edges between catalog items; use to describe relationship needs |
| Catalog rules on objects and fields | `d360_catalog_metadata_get` / `_bulk_fetch` / `_children_list` with enrichments, by catalog `identifier` — see [catalog-search.md](catalog-search.md#respect-the-catalogs-rules-before-you-write-a-need) | owned `enrichments` plus inherited `D360` / `SObjects` / `Org` statements (`SEMANTIC_INSTRUCTION`, `SEMANTIC_DESCRIPTION`); check every need against them |
| DMOs and fields (confirmation; full-list fallback) | data-model-object **get** (`d360_dmo_get`) / **list** | objects with `name`, `fields[].name`, `isEnabled`, `dataSpaceName` |
| Profile DMOs (only when the create schema has a profile-DMO field) | identity-resolution **list** (`d360_ir_list`; keep rulesets for this dataspace and take each ruleset's unified DMO), labels from `d360_dmo_list` | the selectable **Individual / User / Unified Individual** profile objects in the dataspace; present by label and let the user pick exactly one |
| Search indexes (mandatory before writing or compiling a search need; `READY` alone isn't enough) | search-index **list** / **get** (`d360_search_index_list` / `_get`), then a chunk count with the SQL query op — see [search-needs.md](search-needs.md) | `dataspace`, `runtimeStatus` (look for `READY`), `searchType` (vector or hybrid), `vectorDmoDeveloperName` (the exact `*_index__dlm` to cite), `sourceDmoDeveloperName`, `chunkDmoDeveloperName`; chunk count > 0 |
| Semantic models | semantic-model **list** | `count`, `items`, `total` — how the org maps business concepts to objects |

Notes:

- Catalog search hits are candidates. Confirm each with the DMO get op before citing it; the catalog can list deleted objects, the same object twice, or miss a very recent change.
- Catalog rules (admin instructions on objects and fields) limit which data a need may use. Read them for every confirmed object before writing needs; when a rule excludes a requested field, use another allowed field or tell the user the rule.
- The DMO list is large because it includes standard `ssot__` objects, and it is paged. When you fall back to it, page to the end (follow the tool's paging params/cursor) before concluding anything is missing.
- Every dataspace returns the same full list for custom objects, tagged with each object's real `dataSpaceName`. Use `dataSpaceName`, not the query dataspace, to decide where an object lives.
- Custom business objects are the non-`ssot__` names. In the tested org they carried an `ACEIso_` prefix and lowercase fields such as `personid__c`, `status__c`, `sourceupdatedat__c`.
- A search index appears as several DMOs: `<Name>_index__dlm` (the vector DMO), `<Name>_chunk__dlm` and `<Name>_PR__dlm`. Use the `*_index__dlm` object as the search index in a search need, and record it as a search index (not a structured object) in your grounding notes.
- Existing packs show the house style the org already compiles. Read one (via the context-pack-definition list/get op) before writing a new one.
- **Profile DMO: only when the create API supports it.** First check the create op's input schema with `payload_examples` (see [Profile DMO](../SKILL.md#profile-dmo)). If it has no profile-DMO field, skip this entirely: don't list profile DMOs or ask the user for one. If it has the field, the pack needs exactly one: list the dataspace's profile DMOs (the Individual / User / Unified Individual family) through the profile-data-model-object list op, present them by label, and have the user pick exactly one — do not invent a DMO name, and do not fall back to the base `ssot__Individual__dlm` object (it is an internal identity-resolution object, not a selectable profile object). The pick must exist and be enabled in the same dataspace as the pack. This single Profile DMO is what later filters which agents can be offered the pack (at attach time an agent only sees packs whose Profile DMO matches the agent's *effective* Profile DMO, derived from its type by `sf-d360-ace-agent-manage`), so match it to the audience of the agents you expect to use the pack — a **User** profile DMO for User Agents, the base **Individual** profile DMO for Enterprise Agents with no unified profile DMO selected, and the selected **Unified Individual** profile DMO for Enterprise Agents that have one.

## Find candidates by meaning first (catalog search)

Start with catalog search, not the full DMO list. Run `d360_catalog_metadata_search` with the use-case wording (two queries per concept: the business phrasing and the likely object name), scoped to `MetadataType = SObject`, `MetadataSubType = DataModelObject` and `JsonAttributes.dataSpaces = <the pack's dataspace>`, optionally adding `JsonAttributes.dataCloud.creationType = Custom` to skip standard `ssot__` objects. Unescape each hit's `attributes`, keep hits in the pack's dataspace, de-duplicate by name, then confirm every candidate with `d360_dmo_get` (`isEnabled`, `dataSpaceName`, fields) before citing it. Request shape, why the dataspace filter must go with the type filters, search-index handling, and failure signals are in [catalog-search.md](catalog-search.md).

Catalog search is ranked, truncated, and can lag Core, so it only ever **adds** candidates. An empty or short result never proves the domain is absent: fall back to paging the full DMO list (next section) before you conclude anything is missing. Also fall back when the catalog operations are unavailable, denied, or failing. Do not use catalog search to pick the Profile DMO; use the profile-data-model-object list op.

## Page the whole DMO list before concluding anything is missing

This is the fallback when catalog search is unavailable or inconclusive, and the required check before you report that a domain is absent. A single page returned only 200 of 1,349 DMOs in the tested org. A first pass that stopped there wrongly concluded the org had no insurance data. Page to the end before searching the full set. In the tested org the full list contained custom objects with no `ACEIso_` prefix, for example `Policy__dlm`, `PersonPolicyEnrollment__dlm`, `HealthClaim__dlm`, `HealthDependent__dlm`, `HealthPlanRate__dlm`, `HealthInsuranceLifeEvent__dlm`, and a health-document search index (`si_..._index__dlm` with its `_chunk` and `_PR` companions). Standard `ssot__` objects (Claim, InsurancePolicy, CoverageBenefit and many more) were listed too but flagged `isEnabled: false`, so treat them as unavailable unless the object is enabled.

Check `isEnabled` and `dataSpaceName` on every candidate. Read the fields of each object you plan to cite before writing a need.

## Semantic models

The semantic-model list op returns `count`, `items`, `total`. Use it to learn how the org maps business concepts to objects before choosing sources.

## Do not invent data the org lacks

Match the use case to what exists, after catalog search and, if it was inconclusive, after paging the full object list. If the first domain you try is synthetic demo data (subscriptions and playback, retail purchases, food orders, onboarding journeys), keep looking before settling for an analog. When the requested domain is truly absent:

1. Say so plainly and list what does exist.
2. Offer two outputs: a pack on the closest real analog (label it as an analog), and an unverified template in the requested domain's wording with no object names.
3. Do not map a requested concept onto an unrelated object just to make the pack look grounded.

## Authoring lessons to apply by hand

- Write structured needs in business language, not pseudo-SQL. A `Retrieve records from <object>__dlm whose <field>__c equals :<param>. Return <field>__c, …` sentence is fine for the narrowest one-object lookup, but for anything a reader would describe in business terms (multiple sources, a relationship, a time window, a status rule) use business labels, natural conditions, and described relationships — see [authoring.md](authoring.md). Do not ship raw `__dlm`/`__c` names and `equals`/`joined to … where` as the need prose.
- For "latest" or "recent" needs, state the ordering in business phrasing ("most recent first"); do not leave it implicit.
- Give every need a sensible integer `Limit:`. Keep the numbers realistic for the business question; a cap is not a verified platform limit.
- Reviewing a pack by hand against the grammar in [authoring.md](authoring.md) is an authoring check only. It does not establish native compilation or runtime behavior — state those two stages as not done unless you actually ran them.

## Where built-in memory fits

Built-in memory needs (`Builtin: messages`, `Builtin: conversationSummary`) cite no objects, so they need no schema read. Write them directly; see [authoring.md](authoring.md). Never write a memory need as a sentence: it becomes a query need and fails with `WAII_NO_SQL`. Structured and search needs still name verified objects/fields from the selected dataspace, read through the Data 360 MCP server.

If the user only wants an ungrounded template (a sentence plus `:name` parameters, naming no objects), say so and deliver that, but do not present it as matching real org data. State whether the pack you delivered is schema-grounded or an unverified template.

## Hygiene

- Read org schema only through the Data 360 MCP server; do not shell out to the CLI or build Connect paths by hand.
- Keep any scratch notes outside the pack itself. Never put a consumer secret, password or token in a pack or in your grounding notes. The MCP server handles credentials; you should never see one.
