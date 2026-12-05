# Authoring a context pack

How to write a context pack, from a blank [template](../templates/PACK.md) to a pack you can upload.

## Format at a glance

| Section | Required | What it does |
|---|---|---|
| `# PackApiName` | Yes | One H1. The parser requires it, but the pack is identified by the API name you save it under |
| `## Purpose` | Yes | Who the agent helps, the job, one or two example questions, the boundaries. **It also decides who the pack is about** (see below) |
| `## Data Needs` | Yes | One `### needName` per piece of evidence, each ending in a `Limit:` line |
| `## Business Definitions` | No | Shared terms and thresholds the needs rely on, one bullet each |
| `## Parameters` | When any need uses `:name` | One bullet per parameter: `- name: description` |

### Limits

| Item | Limit |
|---|---|
| Data needs per pack | 20, each with a unique name |
| One data need | 4096 characters |
| Pack API name | Starts with a letter or digit, then letters, digits, `_` or `-`; up to 128 characters |
| `Limit:` when omitted | 20 |

## Kinds of data need

| Kind | How you write it | `Limit:` means |
|---|---|---|
| Records | Prose naming the records, the fields, which rows to keep and the order | Maximum rows |
| Document search | Prose saying what to search, plus the search index name when you know it (ends in `_index__dlm`) | Number of hits |
| Graph traversal | Prose with the path through the knowledge graph, for example "Traverse Benefit Plan to Coverage to Topic to Rule". The reference sample adds `#KG` after the need name | Maximum rows |
| Memory or conversation | A single marker (below) | Maximum items |

## Annotations

| Annotation | Where | Example | Meaning |
|---|---|---|---|
| `:name` | Inside a query need, or after `{runtimeFacts}` / `{runtimePreferences}` | `the seller :user_id` | A runtime value. Declare it under Parameters |
| `{profile}` | On one parameter | `- user_id {profile}: trusted current seller User id` | The id of the person the pack is about. At most one per pack |
| `Limit:` | Own line at the end of a need | `Limit: 25` or `Limit: up to 25` | Caps the result count |
| `{summary}` | Alone in a need | `{summary}` | Recap of the conversation so far |
| `{messages}` | Alone in a need | `{messages}` | The conversation transcript |
| `{facts}` | Marker + **required** sentence | `{facts} Facts the seller shared about their territory.` | Facts the user has shared, filtered by the sentence |
| `{preferences}` | Marker + **required** sentence | `{preferences} How the seller likes pipeline summarized.` | Preferences the user has shared, filtered by the sentence |
| `{runtimeFacts}` | Marker + **required** sentence with a `:parameter` | `{runtimeFacts} Enrollment dates confirmed for :planyear` | Facts narrowed by a value passed at runtime |
| `{runtimePreferences}` | Marker + **required** sentence with a `:parameter` | `{runtimePreferences} Insurance preferences narrowed by :coverageType` | Preferences narrowed by a value passed at runtime |

Rules for memory and conversation needs:

- Use one marker per need.
- Only `{runtimeFacts}` and `{runtimePreferences}` take a `:parameter`.

### How `{profile}` is filled

- On the agent's **initial** context pack, the platform fills the `{profile}` parameter from the current user's id.
- On any other pack, the caller must pass it, like any other parameter.

## Who the pack is about: employee or customer

You only choose between **employee** and **customer**, and you choose by how you write the pack.

| Pack is for | Keyed on | How the platform decides |
|---|---|---|
| An employee: seller, service rep, HR user | **User** | The Purpose and query needs describe an employee |
| An end customer | **Individual** | Anything else. This is also the fallback when the platform can't tell |

How the decision works:

- **Only the Purpose and the query needs count.** Memory and conversation needs don't.
- **Field names don't decide it.** A field called "Employee Contribution" doesn't make a pack an employee pack. Say it in plain words, for example "The current user is an employee in a sales role, not an end customer."
- **Unified Individual is automatic.** For customer packs, if your data space has an identity-resolution rule, the pack is also compiled against the unified individual. You don't write anything different for it.
- **API users must also set `profileDmo`** to the matching object when they create the pack.

Example: [SellerAccountInsights](../packs/sales/seller-account-insights/PACK.md) is an employee pack keyed on the User.

## Writing good data needs

- **Scope every personal need to the profile parameter.** For example: "Include only accounts where this user is the owner."
- **Spell out inclusion rules.** "Only ACTIVE, effective on or before now, with no end date or a future end date" works better than "current".
- **Say what empty means.** For example: "Return no records when the seller owns no accounts."
- **Give the order and time window.** For example: "most recently modified first", "closed in the last 12 months".
- **Separate shared reference data from personal data.** For example: "This is a shared plan list, not information about the employee."
- **Use one `:parameter` per concept** and describe it under Parameters.
- **Name the search index** for document search when you know it. It avoids a wrong guess.

## Naming traps in Data 360

| You might write | Write instead |
|---|---|
| contact | **account contact** |
| contact's email | the account contact's **contact point email** (email address) |
| contact's phone | the account contact's **contact point phone** (telephone number) |
| customer (in an employee pack) | the **account** the seller owns |

## Before you publish

A pack goes through these stages. Don't claim a later stage until you have checked it.

1. **Authored:** the Markdown exists and follows this guide.
2. **Compiled:** in your org and data space, every data need shows **COMPILED**. A need that shows **FAILED** is published as failed and never served.
3. **Runtime checked:** the pack returns the expected records for a known user, and nothing for a user with no data or for the wrong user. A need that fails, returns no rows or is missing a parameter is left out of the response, which still succeeds.
4. **Agent checked:** your agent calls the pack and uses what comes back correctly.

The pack doesn't grant access to anything. The host application must still enforce identity, record access and what actions are allowed.
