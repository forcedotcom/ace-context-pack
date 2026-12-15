# Authoring choices and the native parser grammar

You write the Context Pack `.md` by hand and review it against the grammar below. There is no generator or linter; the grammar in this file is the authority, and the "Review checklist" at the end is what you check every pack against before delivering. Worked, ready-to-adapt packs are in [examples.md](examples.md).

Use a narrow purpose: "Explain the recorded status and total of the selected order." State limitations that affect answers, such as no invented delivery promises. Avoid implementation narratives, authentication setup, and framework code inside the pack.

Write each need as a natural-language business request, not pseudo-SQL. The need body is the request handed to the text-to-SQL translator and read by humans reviewing the pack, so describe the data in business terms: what to return, for whom, and which conditions matter. Keep the verified objects/fields you recorded (as notes outside the pack) to ground your review, and do not restate them inside the pack — no raw `__dlm`/`__c` object/field dumps in the Markdown. Prefer business labels over raw API names, natural conditions over operators, and a described relationship over an explicit join.

Do not write a `## Business Concept Scope` section. The native parser accepts it, but it just restates object/field API names and reintroduces the pseudo-SQL content this house style removes from needs. Rely on your own notes for grounding and on the needs' business wording plus the org's semantic model for native grounding; confirm grounding by live compile. (If you are reviewing an existing pack that has the section, that is why it exists — you are not required to keep it.)

Avoid (pseudo-SQL): `Retrieve records from PersonPolicyEnrollment__dlm whose status__c equals :owner_id, joined to Policy__dlm where Policy__dlm.policyid__c equals PersonPolicyEnrollment__dlm.policyid__c. Return enrollmentid__c, coveragetier__c, effectivedate__c. Sort by effectivedate__c descending.`

Prefer (business language): `Return the active plan enrollments for :owner_id, including plan name, coverage tier, enrollment status, and effective date, most recent first. Include only enrollments that are active and effective now. Return no records when none match.`

Both bind `:owner_id` and both can be grounded to the same objects, but the second reads as a requirement and lets the translator and the org's semantic model map concepts to objects. Keep selectors as `:name` parameters, keep `Limit:`, and keep the "return nothing when no match" clause. A member ID plus record ID can express a lookup constraint; it does not prove the caller is authorized for that member. The runtime must bind identity and authorized selectors independently.

Even for a simple single-object lookup, write the need as a readable business request rather than a terse `Retrieve records from <object> whose <field> equals :<param>…` sentence. The terse form is acceptable for the narrowest one-object case, but for anything a reader would describe in business terms (multiple sources, a relationship, a time window, a status rule), use the business-language style above. Do not ship raw `__dlm`/`__c` names and `equals`/`joined to … where` as the need prose when a business phrasing conveys the same requirement.

For search, identify a catalog search-index object that actually exists, and run the index checks in [search-needs.md](search-needs.md) before citing it. A guide DMO, source document, or SQL generation failure is not evidence that an index exists. Describe the evidence to return and its cap; verify metadata filters and actual grounding at runtime. Do not fabricate source/citation field names.

For built-in memory, write a `Builtin:` line, never a natural-language sentence:

```markdown
### conversationSummary
Builtin: conversationSummary
Limit: 3

### conversationMessages
Builtin: messages
Limit: 10
```

The kind is matched exactly against the platform's built-in kinds, so write it in this case: `conversationSummary`, `messages`. (The `Builtin:` label itself is case-insensitive.) A need with a `Builtin:` line skips SQL translation entirely. A memory need written as a sentence ("Return the recent messages in this conversation") is a query need. The translator finds no table for it, and it fails with `WAII_NO_SQL`. That is what the ACE pack trial saw.

The compiler also accepts the starter pack's brace markers: `{summary}` compiles as `conversationSummary` and `{messages}` as `messages`. Both compiled in the trial. Prefer the `Builtin:` line because it is resolved by the parser, not by a later compile step. Accept the markers when reviewing an existing pack, and do not flag them as errors.

`insights` is also a built-in kind (`Builtin: insights`, or the `{memory}`, `{facts}`, `{preferences}` markers, which all compile as `insights` with the rest of the line as the search filter; `{memory}` with no text fails). This skill has not verified it end to end, so do not offer it as a verified memory template. If the user asks for it, write it, say it is unverified on their org, and test it separately.

Runtime availability depends on conversation and owner state. A successful compile does not mean any messages, summary, or memories exist.

## Need design

Choose the smallest set of needs that answers the business question. Each need has a unique, API-safe name and a sensible integer `Limit:`. When the request requires the same scope on every record source — for example `:member_id` and `:record_id` for a selected-record pack — enforce that selector on **every** structured need, not just somewhere in the pack. This is not an authorization policy; it is a scoping convention you must check need by need.

- **Structured record lookup:** name the business entity, the selectors as `:name` parameters, the fields to return (in business terms), ordering when the task depends on latest/top results, and a "return nothing when no match" clause. Author range predicates, joins, aggregates and time windows directly as business language — do not reduce them to `equals`/`joined to … where`.
- **Built-in memory:** `Builtin: messages` or `Builtin: conversationSummary` only, one per need, never a sentence. No `:name` parameters. Built-ins use the authenticated owner / current conversation.
- **Search:** cite exactly one real search-index object (the `vectorDmoDeveloperName` from the index get, spelled exactly) and a declared `:query` parameter. This expresses relevance search only, not a verified ACL filter.

Record the verified objects/fields (exact API names, org id, dataspace, when read) as notes **outside** the pack. For native compilation the dataspace must match the dataspace you target through the Data 360 MCP server; refresh stale schema before native tests. For search, separately establish that the object is a real index before citing it.

Directly authored files can use additional sections when justified; the house style below is the common shape, not every accepted native syntax. If a pack needs a format the house style does not cover, author it to the native contract and confirm by live compile — do not change the user's meaning to fit the house style.

## Native parser grammar

The rules below are the authority for authoring and review. Two layers apply:

- **Native contract** — what the md→json parser enforces (a 400 when violated). Verified against `ContextPackMarkdownParser` on 2026-11-11; the parser source is internal provenance, not something a customer must open. Re-verify by live compile if a newer API version behaves differently.
- **House style** — the stricter shape every `.md` this skill produces must follow. The native parser tolerates some sloppiness (multiple `# ` lines, needs scattered outside any wrapper, non-identifier need names); this skill does not emit those. Where the two layers differ, author to house style — it always satisfies the native contract.

**House style, required for every file this skill creates:**
- Exactly one `# <id>` H1. (The parser ignores extra H1s; house style forbids them — do not write more than one.)
- All `### <name>` needs under a single `## Data Needs` section, in this order: `# <id>`, `## Purpose`, `## Data Needs` with its needs, then optional `## Business Definitions`, then optional `## Parameters`. (The parser finds needs anywhere and ignores the `## Data Needs` header itself; house style requires needs to live under it — keep them there.) `## Business Definitions` is the Context Pack UI's free-text terms section and is fine to include; do not add a `## Business Concept Scope` section — see above.
- Unique, API-safe need names (`^[A-Za-z][A-Za-z0-9_]{0,127}$`).

### Document structure
- Lines are split on `\n`, `\r\n`, or `\r`, and each line is stripped before header matching.
- Header routing, checked in this order: a line starting `### ` opens a data need; `## ` opens a section; `# ` sets the pack id. Any other line is body text for whatever is currently open — the current need, else `## Purpose`, else `## Parameters`, else `## Business Concept Scope`. `## Business Definitions` is an unknown section to the parser, so it is ignored for routing and survives only in the stored raw markdown (see its section below).
- Section names are matched case-insensitively (`## purpose` works). Unknown `##` sections are ignored.
- Native: the parser ignores the `## Data Needs` header itself and finds needs by `### ` appearing anywhere. House style: put every `### ` need under one `## Data Needs` section.

### `# <id>` — required, exactly one
- Must match `^[A-Za-z0-9][A-Za-z0-9_-]{0,127}$` (alphanumeric start, then letters/digits/`_`/`-`, 128 chars max).
- House style: exactly one H1 per file. Native: the parser takes the first `# ` and ignores later ones, but this skill writes only one.

### `## Purpose` — required
- Its body is the pack description. Empty body → 400. Over 2000 characters → 400.

### `### <name>` data needs — 1 to 20 required
- Fewer than 1 or more than 20 → 400. A `### ` with no heading text → 400.
- The parser does **not** require need names to be unique or to match an identifier charset. (House style: need names must be unique, API-safe identifiers.)
- A need is a BUILTIN need if its body contains a `Builtin:` line; otherwise it is a QUERY need.

### Need body lines
- `Builtin: <kind>` (label case-insensitive): marks a builtin need. `<kind>` is passed through verbatim and validated downstream against the `DataNeedBuiltin` enum — an unknown kind → 400. The kind is case-sensitive: `conversationSummary`, `messages`, `insights`. A builtin need carries no request and no parameters, but may still carry a `Limit:`. This is how this skill writes built-in memory (see above).
- `Limit: <value>` (label case-insensitive): the result count cap (`maxItems`).
  - **House style: write `Limit: <n>` — a bare integer and nothing else** (`Limit: 20`, not `Limit: up to 20`). Do not add `up to`, `max`, `approximately`, a range, or any other prose around the number.
  - The parser reads the count as the first run of digits, so `Limit: up to 3` *parses* to 3 — but that tolerance is a parser fact, **not** a license to author it that way. Always emit the bare integer.
  - A decimal count (`Limit: 1.5`) → 400. A `Limit:` with no digits (`Limit: many`) → 400. A count above 2,147,483,647 → 400.
  - A size-style value (`32 KB`, `1.5 KB`, `2 MB`, `… byte`; units kb/kib/kilobyte/mb/mib/megabyte/gb/gib/gigabyte/byte, case-insensitive) is **ignored**, not a cap. Size caps are no longer honored — use an integer item count.
- Every other line is QUERY request text.

### Query needs
- The request is all non-`Builtin:`/`Limit:` body lines joined. Empty request → 400. Over 4096 characters → 400.
- A declared parameter attaches to a query need only when the request references it as `:name`: the `:` must not be preceded by a letter, digit, `_`, `:`, or `/`, and the `name` must not be followed by a letter, digit, or `_`. So `10:30`, `https://host`, and a bare word do not attach a parameter. Builtin needs never receive parameters.

### `## Parameters` — optional
- A single list; each item is `- name: description` (a leading `-` or `*` bullet is optional).
- `name` must match `^[A-Za-z_][A-Za-z0-9_]*$` — it becomes a `:name` SQL bind. Otherwise 400.
- `- name {profile}: description` marks the session owner. At most one `{profile}` in the whole pack (a second → 400); any marker other than `{profile}` → 400. The `{profile}` token is stripped before translation. Write it directly when the pack should scope to the signed-in user.
- A line with no colon, or a blank name before the colon → 400.

### `## Business Definitions` — optional, free-text, emitted by the Context Pack UI
- **What it is for:** the terms and relationships that tell the agent what your business words mean. Define the business vocabulary behind the data needs — what "spouse", "coverage tier", or "active enrollment" means, and how your concepts relate (e.g. "a contract has a counterparty") — so the agent reads the needs the way the business intends.
- **Who provides it:** the customer may give these definitions in plain English; otherwise infer candidates from the use case and propose them for review. It is optional — omit the section entirely if there is nothing worth defining.
- **Grammar:** the official Context Pack editor serializes its "Business Definitions (Optional)" field as a `## Business Definitions` section whose body is a plain markdown bullet list — one free-text definition per item: `- <definition>` (for example `- Active enrollment means a coverage record that is currently effective and not cancelled.`). It is **free text**, not a `term: definition` or `Object: Field` grammar — write each item as a short business sentence. This is how the UI (`agentic-context-engine-ui` `contextPackMarkdown.ts`) writes and reads it, verified 2026-11-18.
- Keep items business-level: say what a term or relationship means, not which objects/fields back it. Object/field API names belong in your grounding notes, not here.
- **The backend parser does not currently extract this section.** It is an unknown `##` section to the markdown→json parser (which handles only Purpose, Parameters, and Business Concept Scope), so it is ignored for parsing and survives only inside the verbatim raw markdown the platform stores and the UI round-trips. Treat it as author/reader-facing context, not as something compiled into a structured need or a grounding constraint; verify any behavioral effect on the target org and version rather than assuming it.
- It is distinct from `## Business Concept Scope` below (which this skill does not emit): that section is an `Object` / `Object: Field, Field` ontology grammar, while Business Definitions is free-text business terms. Do not merge the two or restate catalog object/field API names here.

### `## Business Concept Scope` — recognized by the parser, but this skill does not emit it
- Grammar (for reading existing packs): a single list; each item is `- Object` or `- Object: Field, Field` (comma-separated fields; blank fields skipped).
- House style: do not write this section. It duplicates your grounding notes and reintroduces raw API names into the pack. Keep grounding in your notes; see the "Do not write a `## Business Concept Scope` section" note above.

### Brace markers are a compiler construct, not a parser construct
- The markdown parser does not recognize `{summary}`, `{messages}`, `{memory}`, `{facts}`, `{preferences}`, `{RuntimeFacts}`, or `{RuntimePreferences}` (case-insensitive). A need body containing one, with no `Builtin:` line, parses as a QUERY need whose request text includes the marker.
- The compiler then finds the marker and compiles the need as a built-in instead of translating it to SQL: `{summary}` → `conversationSummary`, `{messages}` → `messages`, the other five → `insights` (the rest of the line becomes the semantic filter).
- One need may use only one kind of marker. Two different markers fail with `ROUTING_FAILED`. `{memory}` with no other text fails, and `{RuntimeFacts}` / `{RuntimePreferences}` need exactly one `:name`.
- This skill writes `Builtin:` lines for new packs and accepts `{summary}` / `{messages}` in packs it reviews. The insights markers fall under the same "unverified" rule as `Builtin: insights`.

## Review checklist

Before delivering, read the pack once against the grammar above and confirm:

- [ ] Exactly one `# <id>` H1, matching `^[A-Za-z0-9][A-Za-z0-9_-]{0,127}$`.
- [ ] A non-empty `## Purpose` under 2000 characters.
- [ ] One `## Data Needs` section with 1–20 `### <name>` needs; optional `## Business Definitions` and then `## Parameters` (if present) come after it.
- [ ] If `## Business Definitions` is present, it is a free-text bullet list of business terms/relationships (not `term: definition` or `Object: Field`, no raw `__dlm`/`__c` names).
- [ ] Every need name is unique and matches `^[A-Za-z][A-Za-z0-9_]{0,127}$`.
- [ ] Each query need has a non-empty request under 4096 characters and a `Limit:` written as a **bare integer** (`Limit: 20`) — no `up to`/`max`/prose, no decimals, no size-style `32 KB`, no non-numeric `many`.
- [ ] Every memory need is a `Builtin: messages` or `Builtin: conversationSummary` line (exact case), or a reviewed pack's `{messages}` / `{summary}` marker — never a sentence asking for messages, a summary, or memory.
- [ ] Every `:name` used in a need is declared under `## Parameters`; every declared parameter is used.
- [ ] Under `## Parameters`, at most one `{profile}` marker and no other `{...}` marker. (Brace markers in need bodies are covered by the memory check above.)
- [ ] Needs read as business language — no raw `__dlm`/`__c` names or `equals`/`joined to … where` operators in the prose.
- [ ] A required scope selector (when the request needs one) appears on **every** structured need.
- [ ] No `## Business Concept Scope` section.
- [ ] Every cited object/field/search index exists in the schema you verified; each search need cites one real `*_index__dlm` that passed the checks in [search-needs.md](search-needs.md).
- [ ] No credentials, real personal records, internal discussion, or deployment instructions anywhere in the pack.
