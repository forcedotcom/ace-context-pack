# Authoring a context pack

How to write a context pack, from a blank [template](../templates/PACK.md) to a pack you can upload.

## Format at a glance

| Section | Required | What it does |
|---|---|---|
| `# PackApiName` | Yes | One H1 with an API-safe name: letters, digits and underscores |
| `## Purpose` | Yes | Who the agent helps, the job, one or two example questions, the boundaries. **It also decides who the pack is about** (see below) |
| `## Data Needs` | Yes | One `### need_name` per piece of evidence, written as business prose, each ending in a `Limit:` line |
| `## Business Definitions` | No | Shared terms and thresholds the needs rely on, one bullet each |
| `## Parameters` | When any need uses `:name` | One bullet per parameter: `- name: description` |

## Annotations

| Annotation | Where | Example | Meaning |
|---|---|---|---|
| `:name` | Inside a data need | `the seller :user_id` | A runtime value supplied by the host application. Declare it under Parameters |
| `{profile}` | On one parameter | `- user_id {profile}: trusted current seller User id` | Marks the parameter that identifies the person the pack is about. At most one per pack |
| `Limit:` | Own line at the end of a need | `Limit: 25` or `Limit: up to 25` | Caps the result count. Always set one |
| `{preferences}` | Alone in a need, with an optional recall query | `{preferences} How the seller likes pipeline summarized.` | Preferences the user has shared |
| `{facts}` | Alone in a need, with an optional recall query | `{facts} Facts the seller shared about their territory.` | Facts the user has shared |
| `{summary}` | Alone in a need | `{summary}` | Recap of the conversation so far |
| `{messages}` | Alone in a need | `{messages}` | Recent messages in the conversation |

Rules for memory needs:

- Use one macro per need.
- Don't add `:parameters` to memory needs. The platform binds them to the current user and conversation.

## Who the pack is about: employee or customer

Every pack is about one kind of person. Today the platform **infers this from the Purpose text**, so say it explicitly.

| Pack is for | Profile object | Say in Purpose | Example |
|---|---|---|---|
| An employee: seller, service rep, HR user | **User** | "The current user is an employee in a sales role, not an end customer." | [SellerAccountInsights](../packs/sales/seller-account-insights/PACK.md) |
| An end customer known in one source system | **Individual** | "The current user is a customer signed in to our website." | |
| An end customer unified across sources | **Unified Individual** | "The current user is a customer; use their unified profile across all channels." | |

When you create the pack through the API, also set `profileDmo` to the matching object. The create API rejects a pack without it.

## Writing good data needs

- **Scope every personal need to the profile parameter.** For example: "Include only accounts where this user is the owner." "Return nothing for any other employee."
- **Say what empty means.** For example: "Return no records when the seller owns no accounts."
- **Give the order and time window.** For example: "most recently modified first", "closed in the last 12 months".
- **Separate shared reference data from personal data.** Say "This is a shared plan list, not information about the employee."
- **Describe relationships in business terms.** For example: "connecting each account contact to its contact point email and contact point phone".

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
2. **Compiled:** in your org and data space, every data need comes back as Success, with its parameters and limits kept.
3. **Runtime checked:** the pack returns the expected records for a known user, and nothing for a user with no data or for the wrong user.
4. **Agent checked:** your agent calls the pack and uses what comes back correctly.

The pack doesn't grant access to anything. The host application must still enforce identity, record access and what actions are allowed.
