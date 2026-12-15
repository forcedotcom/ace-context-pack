# Changelog

Notable changes to the packs in this repository. `main` always holds the latest version of each pack; older versions are in the git history.

## Unreleased

- Added the `sf-d360-context-pack-author` skill (v2.8.0) under `skills/`, synced from `a360/d360-skills` (#139, #145):
  - catalog-first schema discovery with `d360_catalog_metadata_search`, every candidate confirmed with `d360_dmo_get`; paged DMO list as fallback;
  - respects catalog rules (enrichments): `SEMANTIC_INSTRUCTION` is a rule, the most specific rule wins, excluded fields are swapped for allowed ones or left out with the rule quoted;
  - Profile DMO is optional: set only when the live create schema has the field;
  - memory needs written as `Builtin: messages` / `Builtin: conversationSummary`;
  - compile results: slower polling, 202 vs 200 freshness, per-need results, no automatic recompile;
  - search needs: six index checks before writing or compiling; the validate HTTP 500 is documented as a known issue;
  - runtime check via `d360_agent_context_get`, with a four-check bar for "runtime verified";
  - first-time setup for the Salesforce-hosted Data 360 MCP server;
  - standard messages for failed needs (E1–E10);
  - evals: 27 cases, 18 metrics (baseline still unmeasured).

- Corrected the template and `docs/authoring.md` against the platform's authoring reference:
  - added the `{runtimeFacts}` and `{runtimePreferences}` markers;
  - the sentence after `{facts}` and `{preferences}` is now marked required;
  - Unified Individual is now described as automatic, not something authors choose;
  - added the document search and graph traversal need kinds, size limits, the default `Limit:` of 20, how `{profile}` is filled, and the COMPILED/FAILED need statuses.
- Marked `member_id` as the `{profile}` parameter in the three Benefits packs.

- Rewrote `templates/PACK.md` to the real pack format (Purpose, Data Needs, Business Definitions, Parameters), with inline guidance for every section and annotation.
- Added `docs/authoring.md`: annotation reference, employee and customer packs, Data 360 naming traps and pre-publish checks.
- Added Sales pack: `sales-seller-account-insights`, an employee-facing pack keyed on the User.
- Added a **For** column to the README catalog.

- Added Benefits packs: `benefits-claims-status`, `benefits-coverage-explainer`, `benefits-life-event`.
- Initial repository structure, pack template and validation checks.
