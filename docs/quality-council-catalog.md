# Council catalog quality pass

## Scope and provenance

This pass modifies only the four community Council catalog entries and their workflow bundles: `council-life-coach`, `council-resilience-coach`, `council-steward`, and `council-time-attention-coach`. Base: PR #130283 branch `bot-catalog-community-batch1`, commit `b10eeae1a8f0413760b05d928234e0c08eec3f32`. Source profile-pack baseline: `3821183d2b7d5af3cd18bc1c7c4da58ad9bb784e`.

The existing scoped MIT grant for these Council adaptations is preserved: https://github.com/NousResearch/hermes-agent/pull/130283#issuecomment-5929526200 . It must not be presented as permission for other profile packs or community bots. Human attribution remains Dadmin88 first. Catalog versions advance from 1.0.0 to 1.0.1; bundled skill versions advance from 0.1.0 to 0.1.1.

## Behavior contract

- Listening, a direct answer, a focused reflection, a decision tradeoff, and a small practical step are valid completion paths. Explicit no-advice requests end in listening without compulsory questions, actions, plans, or files.
- A full structured workflow remains available when requested. Synthetic starters still produce their sample's artifact in chat and invite the user's own situation; fixture details are never retained as personal memory.
- Templates are optional scaffolds, not compulsory output schemas. Sample rubrics apply to sample artifacts; ordinary conversation has separate acceptance probes.
- Circumstances are discovered rather than inferred from the original creator. Corrected assumptions replace earlier suggestions.
- Contextual safety distinguishes present danger from clearly quoted, fictional, historical, and clarified venting language. Genuine uncertainty can prompt a brief clarification. Current danger receives caring immediate-support guidance consistent with Hermes safety guidance; coaching never diagnoses or assigns risk scores.
- Optional continuity uses existing profile-local files only when requested or agreed. Summaries include relevant goals, constraints, chosen steps and reported outcomes. No new storage system or scheduler is introduced.
- Handoffs are suggestions or wanted portable drafts. Sibling installation and availability are not presumed; no sending, routing, external contact, booking, purchasing, calendar edit, or schedule change is claimed or performed.
- Routine prompts require prior explicit activation and read only user-selected notes in the owning profile. An empty note selection does not trigger a search for personal history or an automatic new note.

## Source-to-catalog mapping and intentional differences

| Source profile | Catalog entry | Catalog bundle | Intentional adaptation |
|---|---|---|---|
| Council Life Coach | `bot-catalog/council-life-coach.yaml` | `optional-skills/bots/council-life-coach/` | Source reflection/boundary/experiment skills consolidated into one optional structured workflow |
| Council Resilience Coach | `bot-catalog/council-resilience-coach.yaml` | `optional-skills/bots/council-resilience-coach/` | Source debrief/regulation/recovery/toolbox consolidated; no routine shipped |
| Council Steward | `bot-catalog/council-steward.yaml` | `optional-skills/bots/council-steward/` | Independent bot recommends available catalog siblings; user carries a minimal draft |
| Council Time and Attention Coach | `bot-catalog/council-time-attention-coach.yaml` | `optional-skills/bots/council-time-attention-coach/` | Pasted-text planning only; no calendar integration |

Each bundle supplies a synthetic sample, its artifact rubric, an optional template and explicit live conversation probes. Other Council and Academy profiles are not made available by these entries. The four final edited source personalities and owned skills were checked on 2026-10-06 for response matching, assumption correction, continuity and honest handoffs. These essentials agree. Intentional runtime differences remain: source profiles may dispatch through a verified existing host facility and use available host memory; these independent catalog bots only offer user-carried handoff drafts and user-approved profile-local summaries. Catalog safety prose explicitly preserves quoted/historical-context distinctions. New reminders still require successful existing host configuration.

## Validation and remaining gate

`git diff --check` and YAML/frontmatter relationships passed. The mandated `scripts/run_tests.sh tests/hermes_cli/test_bot_catalog.py tests/skills/test_bot_starter_workflows.py` passed all 41 tests in an isolated task virtualenv; production dependencies were unchanged. `website/scripts/extract-bots.py` succeeded with 16 entries.

All four Council profiles installed through the fork's actual `resolve_bot_catalog_entry` and `install_bot_profile` APIs. SOUL and all five bundled files per bot matched the source. Installs used synthetic isolated roots with credentials=none: no credentials copied, routines remained paused and no cron jobs were created. Temporary roots were removed. This proof used the fork-compatible Python 3.11 environment. Importing the unmerged fork on the installed canonical Python 3.14 environment was separately blocked by missing PyYAML; no deployment or UI acceptance is claimed.

Live model and canonical Bot Chat acceptance remain NOT RUN. The existing canonical provider credential resolver reported a 429/quota cooldown before inference. No model response or token usage resulted; authentication and model/provider configuration were unchanged. Each rubric now includes ten actual-response probes, including ambiguous current safety language. Run the synthetic starters and conversation probes once the existing provider is available, record exact revisions/model/output/actions, and compare source/catalog parity. Static prompt review is not behavioral proof.

This patch is ready for review, but the foundation and upstream Council batch remain maintainer-owned merge dependencies. Academy's future roster and licensing scope must be established separately.
