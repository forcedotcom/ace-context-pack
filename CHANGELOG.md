# Changelog

Notable changes to the packs in this repository. `main` always holds the latest version of each pack; older versions are in the git history.

## Unreleased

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
