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
> See [docs/authoring.md](../docs/authoring.md) for the full annotation reference, how a pack decides who it is about, naming traps and limits.

# <PackApiName>

> **Guide: title**
>
> One H1 per pack. The parser requires it, but the pack is identified by the API name you give it when you save it, not by the H1. Use the same name in both to avoid confusion: letters, digits, underscores or hyphens, starting with a letter or digit, up to 128 characters.

## Purpose

<Who the agent is helping, what job it is doing and why it needs this context. Say who the current user is, for example "an employee in a sales role" or "a customer signed in to our website".>

<One or two example questions, for example: "Which of my deals are slipping?" or "Is my claim still pending?">

<What the agent must not do, for example: "Do not change records, commit to pricing, or share one customer's data with another.">

> **Guide: Purpose**
>
> - **Required.** This is the most important section.
> - **It decides who the pack is about.** The platform reads the Purpose and the query needs and decides whether the pack is for an **employee** (keyed on the User) or a **customer** (keyed on the Individual). If it can't tell, it treats the pack as a customer pack. Say it explicitly, for example "The current user is an employee in a sales role, not an end customer."
> - Include one or two example questions the agent should be able to answer.
> - State the boundaries: what the agent must not infer, promise or change, and what an empty result means.

## Data Needs

> **Guide: Data Needs**
>
> - **Required.** Add one H3 per piece of evidence the agent needs, up to **20** per pack, each with a unique name and at most **4096 characters**. The H3 name, for example `openOpportunities`, is the name the agent sees.
> - There are two kinds of need:
>   - a **query need**: prose describing records, a document search or a graph traversal;
>   - a **memory or conversation need**: a single marker such as `{facts}` or `{summary}`.
> - End every need with a `Limit:` line. If you leave it out, the limit is 20.

### <recordsNeed>

<Return the <records> for <the person or record> :<parameter_name>, including <the facts the agent needs>, <ordering>. Include only <inclusion rule>. Return no records when <condition>.>

Limit: up to 10

> **Guide: query need, records**
>
> - Cover what to return, **for whom** (reference a `:parameter`), which related records to follow, the order (for example "newest first") and any time window.
> - Spell out inclusion rules. "Only ACTIVE, effective on or before now, with no end date or a future end date" works better than "current".
> - Name objects and fields the way a business user would. In Data 360 a contact is an **account contact**, and email addresses and phone numbers live in separate **contact point email** and **contact point phone** objects.

### <documentSearchNeed>

<Search the <published handbook or knowledge collection> for passages that match :query. Return the matching passage text, its source record and relevance score. Use search index <index_api_name>_index__dlm.>

Limit: 3

> **Guide: query need, document search (optional)**
>
> Say what to search and name the search index when you know it; its API name ends in `_index__dlm`. Here `Limit:` is the number of hits returned.

### <graphNeed> #KG

<Return <knowledge graph name> rules that apply to <the records> of :<parameter_name>. Traverse <Node A> to <Node B> to <Node C>. Include <fields>. Keep only rules that relate to <topic>.>

Limit: 5

> **Guide: query need, graph traversal (optional)**
>
> Write the path through the knowledge graph in the sentence, for example "Traverse Benefit Plan to Coverage to Topic to Rule". The reference sample puts `#KG` after the name of a graph need, as shown above.

### <memoryNeed>

{preferences} <Required sentence describing which preferences to recall, for example: Preferences the user has shared about how they like pipeline summarized.>

Limit: 5

> **Guide: memory and conversation needs (optional)**
>
> Each of these needs holds exactly one marker and a `Limit:` line. Here `Limit:` caps the number of items.
>
> | Marker | Returns | What follows the marker |
> |---|---|---|
> | `{summary}` | A recap of the conversation so far | Nothing |
> | `{messages}` | The conversation transcript | Nothing |
> | `{facts}` | Facts the user has shared | **Required** sentence describing which facts to recall |
> | `{preferences}` | Preferences the user has shared | **Required** sentence describing which preferences to recall |
> | `{runtimeFacts}` | Facts narrowed by a value passed at runtime | **Required** sentence that includes a `:parameter`, for example `Enrollment dates confirmed for :planyear` |
> | `{runtimePreferences}` | Preferences narrowed by a value passed at runtime | **Required** sentence that includes a `:parameter`, for example `Insurance preferences narrowed by :coverageType` |
>
> Only `{runtimeFacts}` and `{runtimePreferences}` take a `:parameter`. Memory needs don't count when the platform decides whether the pack is for an employee or a customer.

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
> - Mark **at most one** parameter with `{profile}`: the id of the person the pack is about. Its name doesn't have to be `user_id`.
> - On the agent's **initial** context pack, the platform fills the `{profile}` parameter from the current user's id. On any other pack, the caller must pass it like any other parameter.
> - The caller supplies every other parameter at runtime. A need whose parameter is missing is left out of the response.
> - The pack never grants access by itself. The host application must still enforce identity and record access.
