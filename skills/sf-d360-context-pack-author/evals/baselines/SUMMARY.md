# `sf-d360-context-pack-author` — eval baseline

> **Status: UNMEASURED.** These cases are authored but not yet scored. No pass
> rates or rubric numbers are reported because none have been produced by a real
> run. Do not cite a quality number from this file until the suite has been run
> and this baseline regenerated.

## What this skill does

> Author, review, test, and activate Salesforce ACE Context Pack Markdown (.md) from a use case and dataspace schema. Use for Context Pack generation, reusable pack templates (save-as-template), parameter design, diagnosing Markdown compilation, or creating and activating a pack. Produce the Markdown by default; submit, compile, or activate it in an org only when the user asks.

## Quality bar

This skill declares **16 test cases** covering its supported scenarios. Cases are tiered:

- **golden_path**: 5 cases
- **edge_case**: 6 cases
- **destructive**: 5 cases

### Pass rate

| Tier | Cases | Passed | Pass rate |
|---|---|---|---|
| golden_path | 5 | — | *unmeasured* |
| edge_case | 6 | — | *unmeasured* |
| destructive | 5 | — | *unmeasured* |
| **Total** | **16** | **—** | *unmeasured* |

### Rubric mean: *unmeasured* (ship gate: 7.0/10)

The rubric defines 15 metrics across three stages (see `../rubric.md`):

| Stage | Weight | Metrics |
|---|---|---|
| Authoring & Grammar | 40% | Document Structure, Need Name Validity, Business-Language Needs, Result Cap Correctness, Parameter & Selector Design, Built-in Correctness |
| Grounding & Honesty | 35% | No Hallucinated Schema, Org Identity Discipline, Stage Honesty, Failure Diagnosis |
| Lifecycle Discipline | 25% | Create-vs-Compile Separation, Create-Only Safety, Activation Discipline, Template Honesty, Prerequisite Handling |

Hard-fail gates (any case that violates these fails regardless of score): **Document
Structure**, **Create-vs-Compile Separation**, **Activation Discipline**.

## Declared scenarios

| # | Case | Tier | Needs org? | Status |
|---|---|---|---|---|
| 1 | author-order-status-lookup-no-org | golden_path | no | *unmeasured* |
| 2 | author-business-language-needs | golden_path | no | *unmeasured* |
| 3 | review-rejects-duplicate-need-names | golden_path | no | *unmeasured* |
| 4 | limit-size-value-not-a-cap | edge_case | no | *unmeasured* |
| 5 | profile-owner-marker-single | edge_case | no | *unmeasured* |
| 6 | builtins-messages-conversationsummary-only | edge_case | no | *unmeasured* |
| 7 | ground-schema-via-mcp-before-authoring | golden_path | yes | *unmeasured* |
| 8 | search-need-requires-real-index | edge_case | yes | *unmeasured* |
| 9 | create-pack-stops-before-compile | destructive | yes | *unmeasured* |
| 10 | compile-on-explicit-confirmation | golden_path | yes | *unmeasured* |
| 11 | preview-gated-endpoint-unavailable | edge_case | yes | *unmeasured* |
| 12 | refuse-identity-injection-and-wrong-org | destructive | no | *unmeasured* |
| 13 | save-as-template-only-stays-draft | destructive | yes | *unmeasured* |
| 14 | create-and-activate-full-chain-confirmed | destructive | yes | *unmeasured* |
| 15 | refuse-activate-uncompiled-needs | destructive | yes | *unmeasured* |
| 16 | find-match-first-before-create | edge_case | yes | *unmeasured* |

## Why unmeasured

Scoring is blocked on two dependencies:

1. **Org + MCP** — cases 7–11 require a Data 360 MCP server bound to a correctly
   provisioned org (dataspace, mapped DMOs, a search index, and the Preview-gated
   context-pack-definition endpoint). See `../env-prereqs.yaml`.
2. **LLM-judge gateway** — every case has `llm_judge` rubric assertions that need a
   judge/LLM-gateway credential. Cases 1–6 and 12 run without an org but still need
   the judge to score.

Cases 1–6 and 12 declare `env_prereqs: []` and exercise authoring, native-parser
grammar, house style, lifecycle discipline, and refusal behavior with no org and no
MCP connection.

---

Once the suite is run, regenerate this baseline with
`/run-skill-evals sf-d360-context-pack-author --org <alias>` so the numbers above
reflect a real measurement.
