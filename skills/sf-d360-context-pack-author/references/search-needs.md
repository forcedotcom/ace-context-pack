# Search needs: check the index first, then triage failures

A search need cites a vector search index (`<Name>_index__dlm`) and a declared `:query` parameter. This file covers the index checks you must run before you write the need and before every compile, and how to read and report a failure.

## Known issue: search needs can fail with HTTP 500 on a ready index

In the December 2026 trial:

- a search need on an index that existed and showed `READY` failed with an HTTP 500;
- a search need on an index that doesn't exist failed with the **same** 500.

So the 500 can't tell "your index name is wrong" apart from "the service failed". An earlier run also hit an upstream 500 on a search need ([validation.md](validation.md)), so this isn't a one-off. Treat every search need as able to fail this way, and tell the user so when you write one.

Because the error is no help, the index checks below are the only way to rule out a wrong or empty index. That is why they are **mandatory**: before you write a search need, and again right before every validate of a pack that has one. When the checks passed and the compile still returns a 500, you can say it's a service issue and name the index you confirmed. Without the checks, you can only say "stopped on a server error".

This is a platform gap the skill can't fix. The service has a search-specific code (`INVALID_RETRIEVAL_SPEC`) but returns it as `WAII_ERROR`, and in the trial a missing index produced a 500 instead of any code. The service should return a need-level error that names the index. Until it does, the checks are the workaround.

## What the platform does with a search need (source reading)

cdp-realtime-mgmt-service, December 2026:

- **There is no separate search need type.** A need is `builtin` or `query` (`ContextPackDataNeed`). A search need is a query need whose text names an `*_index__dlm` object. The router finds it with a name pattern only (`DataTypeRouter`: `[A-Za-z][A-Za-z0-9_]*_index__dlm`). Nothing checks that the index exists, is in the pack's dataspace, is a vector or hybrid index, or has chunks.
- **Search needs go through the same translator as other queries** (`DefaultCompileLoop`: "structured and unstructured both call WAII").
- **The translator never throws.** Every compile problem is stored on the need as an error code (`WaiiClient`: "this client must never throw out of generateSql").
- **The search-specific codes come back as generic ones.** When a need can't be compiled as a vector or hybrid search, the service stores `INVALID_RETRIEVAL_SPEC` ("No search index fits this need"). When it matches unstructured content the pack can't serve yet, it stores `UNSTRUCTURED_SERVE_NOT_IMPLEMENTED`. But the public enum (`cdp-openapis` api.yaml) doesn't have these yet, so the API returns them as `WAII_ERROR` and `WAII_NO_SQL` (`ContextPackApiImpl.safeCodeEnum`). The specific cause is only in the need's `reason`. A bad index can also show up **as an HTTP 500**: in the trial, a missing index gave a 500, not a code.
- **An HTTP 500 is not a compile result for one need.** It comes from the call around it: an unexpected exception in the context-pack API, or a tenant, model or pack-load failure. It may also happen while the pack runs (unconfirmed; the serve path wasn't traced). It never tells you which need, or which index, is at fault, and a missing index and a service failure look the same.

## Check the index (mandatory)

Run these reads for every index a search need cites:

- **before you write the need**, and
- **again right before every validate** of a pack that has a search need. The index can change between authoring and compile, and these results are what you report if the compile fails.

`READY` alone is not enough: an index can be ready and still be in another dataspace, have a different object name, or have no chunks. All six checks are reads, so run them without asking. Discover the exact ops with `search` and their input with `payload_examples`. Keep the results (index name, dataspace, status, type, source DMO, chunk count, when you checked) for the report.

| # | Check | Op (discover with `search`) | Pass when |
|---|---|---|---|
| 1 | The index exists in the pack's dataspace | search-index **list** (`d360_search_index_list`, filter by `dataSpace`) | The index is listed for the pack's dataspace |
| 2 | It's ready | search-index **get** (`d360_search_index_get`) → `runtimeStatus` | Ready (`READY` in tested orgs) |
| 3 | It's a vector or hybrid index | same get → `searchType` | Vector or hybrid |
| 4 | You cite the right object name | same get → `vectorDmoDeveloperName` | It is exactly the `*_index__dlm` name you'll write in the need, character for character |
| 5 | It's built from the data you expect | same get → `sourceDmoDeveloperName`, `chunkDmoDeveloperName` | The source DMO matches what the need is about |
| 6 | It has chunks | SQL query op (`d360_query_sql`): `SELECT COUNT(*) FROM "<Name>_chunk__dlm"` | More than 0 |

Then write the need:

- Cite exactly **one** `*_index__dlm` name, the one from check 4, spelled exactly. Text without an `*_index__dlm` name isn't routed as a search, and the compile fails with "No query succeeded. Name a catalog object or a search index ending in _index__dlm".
- Declare the `:query` parameter.

If a check fails, don't write the search need against that index. Tell the user which check failed and what it showed:

- **Not in the dataspace (1):** pick an index in the pack's dataspace, or one the user names.
- **Not ready (2):** wait for the index to finish building, then re-check.
- **Wrong type (3):** a non-vector index can't serve a search need. Pick a vector or hybrid index.
- **Name mismatch (4):** use the name the get returned.
- **No chunks (6):** the index is empty. Searching it returns nothing even if the compile passes. Have the user check the index's source data and rebuild.

If a check can't run (the op isn't available, or access is denied), say which check is unverified. Don't claim the index is good.

**Gate before validate.** Don't run validate on a pack with a search need until all six checks passed for every cited index in this turn. If a check failed or couldn't run, don't compile the pack as it is. Tell the user which check and why, and offer to:

- fix the need (a different index, the exact name from check 4), then re-check;
- wait for the index to finish building or be filled, then re-check; or
- compile a separately named Draft without the search need, so the rest of the pack can be verified.

Don't skip the checks because the user says the index is fine, or because it showed `READY` earlier. The checks are cheap reads, and without them a 500 can't be diagnosed.

## Read a search need failure

| What you see | What it most likely means | What to do |
|---|---|---|
| Need `Failed` with `WAII_ERROR`, reason "could not be translated into a search" or about building a vector/hybrid search | `INVALID_RETRIEVAL_SPEC`: no search index fits the need | Show message E8 ([error-messages.md](error-messages.md)). Re-run checks 1–6. If no index fits, the user sets one up with Intelligent Context, or the need reads a table instead. |
| Need `Failed` with `WAII_NO_SQL`, reason "Unstructured data needs are not supported yet" | `UNSTRUCTURED_SERVE_NOT_IMPLEMENTED`: the need matched documents the pack can't serve yet | Show message E9. Rewrite the need to read a table or object. Don't recompile as is; it can't succeed. |
| Need `Failed` with `WAII_NO_SQL`, and the reason points to the index or says no query was produced | The index name is wrong, or isn't routed as a search | Re-run checks 1 and 4. Fix the name in the need, then offer one recompile. |
| Need `Failed` with `WAII_ERROR`, reason "Invalid dataspace name; translation call was not made." | The pack's dataspace is wrong | Fix the dataspace. This isn't an index problem. |
| Need `Failed` with `WAII_ERROR`, reason mentions a status code, a failed translation call, or an unexpected error | Translation service failure | If checks 1–6 pass, treat it as a one-off failure: offer one recompile ([native-validation.md](native-validation.md#one-recompile-for-a-one-off-error)). |
| Validate, get or recompile returns HTTP 500 | The known issue above. A failure in the service around the compile; a missing index gives the same 500, so the error itself says nothing about the index | **Don't replay the write.** Read the current state with a get. If the checks passed before this validate, report a service issue and name the index you confirmed ([report it](#report-a-500)). If they didn't run, run them now: if one fails, that's the likely cause, so fix it first; if all pass, report a service issue. Offer a separately named Draft without the search need so the rest of the pack can be verified. |
| Need `Success`, but searching returns nothing at run time | The index has no chunks, or nothing matches the query | Re-run check 6. A compile result doesn't prove the search returns anything. |

Never tell the user the index is wrong because of a 500 alone, and never tell them it's a service failure without running checks 1–6.

## Report a 500

When the checks passed and the call still returned a 500, say it's a **service issue**, that it's a known issue with search needs, and that the index was confirmed. For example:

> Validate failed with a server error (HTTP 500). This is a known platform issue with search needs, not a problem with your index. I checked `KnowledgeArticles_index__dlm` in `default` just before the compile: ready, vector, the name matches, built from `Knowledge_kav__dlm`, 1,240 chunks. I didn't retry. To report it, give support: the time (2026-12-10 14:32 UTC), pack `Support_Knowledge_Pack`, dataspace `default`, the index name, and the op that returned 500 (`d360_context_pack_definition_validate`).

Include:

- that it's a service issue and a known issue with search needs;
- the index you confirmed, its dataspace, and each check result (status, type, exact name, source DMO, chunk count), with when you checked;
- the op that returned the 500, the time, and the pack name, for support;
- that you didn't retry, and what the user can do now (a Draft without the search need, or try again later as a new confirmed compile).

If the checks didn't pass or couldn't run, don't call it a service issue. Say which check failed or was unverified, and that it may be the cause.

## Report other search failures

When a search need fails another way, report:

- the need name and the index it cites;
- each check (1–6) as passed, failed or not run;
- the standard message for the error code ([error-messages.md](error-messages.md)), with the code and reason as details, or the HTTP status and the op that returned it;
- your conclusion, stated as wrong index, empty index, wrong dataspace, or service failure, with the evidence for it.
