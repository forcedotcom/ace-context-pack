# Error messages for failed data needs

When a need comes back `Failed`, show the user the message for its error code from the table below: the **heading**, then the **body** with the placeholders filled in. Don't show a bare code, and don't make up other wording. Keep the server's `reason` and `resolutionHint` as details below the message, for whoever has to fix the pack.

Placeholders:

- `<need>`: the need's name as written in the pack (its `###` heading).
- `<dataspace>`: the pack's dataspace.

## Messages

| # | Code | Heading | Body | Set up data |
|---|---|---|---|---|
| E1 | `WAII_NO_SQL` | We couldn't find data for this need. | Nothing in the `<dataspace>` data space clearly matches "`<need>`". The data may not be set up there, or the description may be too general. Name the object and fields you want, for example "Opportunity: Name, Amount, Stage, Close Date." | Yes |
| E2 | `WAII_ERROR` | We couldn't check this need right now. | The matching service returned an error while checking "`<need>`". This is sometimes temporary, so run Check for Matching Data again. If it fails again, the data for this need may not be set up in `<dataspace>`. | Yes |
| E3 | `ROUTING_FAILED` | We couldn't read this need. | The description for "`<need>`" is empty, or we couldn't tell what data it asks for. If the description looks right, this may be temporary, so run Check for Matching Data again. | No |
| E4 | `INVALID_DATA_NEED_REQUEST` | This need isn't specific enough to look up. | We couldn't turn "`<need>`" into a lookup. Say which data you want and what to filter on, for example "the case number, subject and status of open cases owned by the user." | No |
| E5 | `NOT_A_SELECT` | This need can only read data. | Data needs look up data. They don't change it. We couldn't build a read-only lookup for "`<need>`". Describe what to look up, not what to change. | No |
| E6 | `DISALLOWED_PLACEHOLDER` | This need uses a value that isn't defined. | "`<need>`" refers to a value that the pack doesn't declare as a parameter. Declare it as a parameter in the pack, or take it out of the description. | No |
| E7 | `INVALID_PARAM_BINDING` | We couldn't connect a parameter to your data. | A parameter in "`<need>`" doesn't match a field of the right type in `<dataspace>`. Check the parameter's name and type against the object's field. | No |
| E8 | `INVALID_RETRIEVAL_SPEC` | No search index fits this need. | "`<need>`" looks like a search over text or documents, but `<dataspace>` has no search index that fits. Set one up using the Intelligent Context feature, or describe a table or object to read instead. | Yes |
| E9 | `UNSTRUCTURED_SERVE_NOT_IMPLEMENTED` | Documents and text sources aren't supported here yet. | We matched "`<need>`" to unstructured content, such as documents. Context packs can't use that kind of source yet. Describe a table or object instead. | No |
| E10 | Any other code, or none | We couldn't match this need. | We couldn't match "`<need>`" to data in `<dataspace>`. Check that its description names the object and fields you want and that the data is set up there, then run Check for Matching Data again. | Yes |

E10 covers every code not listed above, for example `WAII_AMBIGUOUS_FIELD`, `WAII_SDM_CLARIFICATION`, `MULTIPLE_OWNER_PLACEHOLDERS`, `KG_COMPILATION_NOT_IMPLEMENTED` and `INSIGHTS_SERVE_NOT_IMPLEMENTED`.

**Set up data = Yes** means the data may not be set up in the dataspace. After the message, offer that as a next step: name what's missing (the object, the fields, or a search index) and say it has to be set up in `<dataspace>` before the need can match. Don't set it up from this skill. For **No** rows the fix is in the pack's Markdown, so offer the edit instead.

**"Run Check for Matching Data again"** is the compile (validate) step. In this skill it's still a write: offer it as **one** confirmed recompile ([native-validation.md](native-validation.md#one-recompile-for-a-one-off-error)). Never run it without a yes, even when the message says to run it.

## Finding the right code

The API doesn't return every code above as is. `ContextPackApiImpl.safeCodeEnum` (`a360/cdp-realtime-mgmt-service`) changes some of them so that a polling client always gets a known code:

| Real code | Code the API returns |
|---|---|
| `ROUTING_FAILED`, `INVALID_RETRIEVAL_SPEC` | `WAII_ERROR` |
| `UNSTRUCTURED_SERVE_NOT_IMPLEMENTED`, `KG_COMPILATION_NOT_IMPLEMENTED`, `INSIGHTS_SERVE_NOT_IMPLEMENTED` | `WAII_NO_SQL` |
| `INVALID_PARAM_BINDING` | no code |

The real code is still in the reason. So pick the row this way:

1. If the error has a specific code from the table (`code` or `errorCode`), use that row.
2. Otherwise, if the `reason` or `hint` matches one of these server messages, use the matching row:

   | Reason contains | Row |
   |---|---|
   | "data type of this data need could not be determined" | E3 `ROUTING_FAILED` |
   | "could not be translated into a search", or mentions building a vector or hybrid search | E8 `INVALID_RETRIEVAL_SPEC` |
   | "Unstructured data needs are not supported yet" | E9 `UNSTRUCTURED_SERVE_NOT_IMPLEMENTED` |
   | "declared filter parameter could not be bound" | E7 `INVALID_PARAM_BINDING` |
   | "Knowledge graph data needs are not supported yet" or "Insights filters are not supported yet" | E10 |

3. Otherwise use the row for the code the API returned, or E10 if there's no code.

If you can't tell which row applies, use the row for the returned code. Don't guess a more specific one.

## How to show it

For each failed need:

```
**<Heading>** (<need>)
<Body, placeholders filled>
Details: <code>, "<server reason>"; suggested fix: "<resolutionHint>"
Next step: <set up data in <dataspace>, edit the need, or one confirmed recompile>
```

Example:

> **No search index fits this need.** (`relevantArticles`)
> "relevantArticles" looks like a search over text or documents, but `default` has no search index that fits. Set one up using the Intelligent Context feature, or describe a table or object to read instead.
> Details: `WAII_ERROR`, "This data need could not be translated into a search."
> Next step: set up a search index over the articles in `default`, or change the need to read a knowledge object. I can recompile once after that, if you confirm.

These messages are for needs that came back `Failed`. An HTTP 500 on the validate or get call isn't a need result: report it as described in [search-needs.md](search-needs.md#report-a-500) or under stop on uncertainty in [native-validation.md](native-validation.md).

The rest of the diagnosis still applies. A message doesn't prove the data is missing. Check the live schema before switching a need to another source ([native-validation.md](native-validation.md#troubleshooting)).
