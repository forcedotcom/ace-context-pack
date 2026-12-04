---
name: <industry>-<pack>
description: One line on what this pack covers, who it is for and when to use it.
metadata:
  industry: <industry>
  status: published
  lastUpdated: YYYY-MM-DD
---

<!-- Template for new packs. Copy to packs/<industry>/<pack>/PACK.md, fill in each section, then delete every "Guide" block. -->

> **Guide: how to use this template**
>
> A context pack describes, in plain business language, the evidence an agent needs for one job. The platform compiles that text against the data in your data space. You don't write SQL, field names or JSON.
>
> 1. Fill in each section below. Text in `<angle brackets>` is a placeholder.
> 2. Delete every **Guide** block, including this one.
> 3. Upload or paste the Markdown from the H1 title onward. The frontmatter between the `---` lines is catalog metadata for this repository only.
>
> See [docs/authoring.md](../docs/authoring.md) for annotations, choosing who the pack is about, naming traps and worked examples.

# <PackApiName>

> **Guide: title**
>
> One H1 per pack. Use an API-safe name with letters, digits and underscores, no spaces, for example `Seller_Account_Insights` or `SellerAccountInsights`.

## Purpose

<Who the agent is helping, what job it is doing and why it needs this context. Say who the current user is, for example "an employee in a sales role" or "a customer signed in to our website".>

<One or two example questions, for example: "Which of my deals are slipping?" or "Is my claim still pending?">

<What the agent must not do, for example: "Do not change records, commit to pricing, or share one customer's data with another.">

> **Guide: Purpose**
>
> - **Required.** This is the most important section.
> - **It decides who the pack is about.** The compiler reads the Purpose to decide whether the pack serves an **employee** (keyed on the User object) or an **end customer** (keyed on an Individual or Unified Individual). Say it explicitly, for example "The current user is an employee in a sales role, not an end customer."
> - Include one or two example questions the agent should be able to answer.
> - State the boundaries: what the agent must not infer, promise or change, and what an empty result means.

## Data Needs

> **Guide: Data Needs**
>
> - **Required.** Add one H3 per piece of evidence the agent needs. The H3 name, for example `open_opportunities` or `openOpportunities`, is the name the agent sees, so keep it short and descriptive.
> - Write each need as ordinary prose. Cover what to return, **for whom** (reference a `:parameter`), which related records to follow, the order (for example "newest first"), any time window, and what "no records" means.
> - Name business objects the way your data space names them. In Data 360 a contact is an **account contact**, and email addresses and phone numbers live in separate **contact point email** and **contact point phone** objects.
> - End every need with a `Limit:` line. Missing limits are not treated as "unlimited", and capped results are not guaranteed to be complete.

### <need_name>

<Return the <records> for <the person or record> :<parameter_name>, including <the facts the agent needs>, <ordering>. Include only <scope rule>. Return no records when <condition>.>

Limit: up to 10

### <shared_reference_need>

<Shared, non-personal reference data the agent needs, such as a plan list or a rate card. Say explicitly that it is not about the current user.>

Limit: up to 10

### <memory_need>

{preferences} <Optional recall query, for example: Preferences the user has shared, such as how they like summaries formatted.>

Limit: 5

> **Guide: memory needs (optional)**
>
> A memory need holds exactly one macro and nothing else except an optional recall query and a `Limit:` line. Don't add `:parameters` to memory needs; the platform binds them to the current user and conversation.
>
> | Macro | Returns | Recall query allowed |
> |---|---|---|
> | `{preferences}` | Preferences the user has shared | Yes, after the macro |
> | `{facts}` | Facts the user has shared | Yes, after the macro |
> | `{summary}` | A short recap of the conversation so far | No |
> | `{messages}` | Recent messages in the conversation | No |

## Business Definitions

- <A term the agent must interpret consistently, for example: "An open opportunity is one that is not closed.">
- <A derived rule, for example: "A slipping deal is an open opportunity whose close date has passed, or is within the next 30 days with a probability under 50 percent.">

> **Guide: Business Definitions (optional)**
>
> Use this section for terms and thresholds that several needs rely on, so you define them once. Keep each definition to one bullet.

## Parameters

- <parameter_name> {profile}: <The current user's identifier, supplied by the platform from the signed-in session and never taken from what the user types.>
- <other_parameter>: <What it is, who supplies it and which values are allowed.>

> **Guide: Parameters**
>
> - Required when any need uses a `:parameter`. Declare every `:parameter` you reference, one bullet each: `- name: description`.
> - Mark **at most one** parameter with `{profile}`. It identifies the person the pack is about, either the User for employee packs or the Individual or Unified Individual for customer packs. Its name doesn't have to be `user_id`.
> - Parameters are filled in by the host application at runtime. Say where each value comes from and that it is trusted. The pack never grants access by itself; the host must still enforce identity and record access.
