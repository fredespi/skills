# WIP: Package the amd/skills behavioral-eval harness as a reusable dependency

**Stage:** 5-awaiting-design-approval — technical design written; awaiting fres's design gate
**Branch:** feat-eai-7914-behavioral-harness-package
**Pre-PR-check:** none
**Ticket:** EAI-7914 (Jira, project EAI, Feature, component `skills`) · WL-373
**Repo:** fork `fredespi/skills` of `amd/skills`
**Worktree:** `~/Developer/amd-skills-wt/feat-eai-7914-behavioral-harness-package`
**Last Updated:** 2026-08-10

> Full handoff/scratch context lives at the worktree root:
> `~/Developer/amd-skills-wt/feat-eai-7914-behavioral-harness-package/WIP-EAI-7914.md`
> (that file is the detailed source of truth; this one is the progress-branch index).

## Problem

`amd/skills` offers structural checks *by reference* (a `uses:` reusable workflow) but
its behavioral-eval harness (`eval/behavioral/`) has NO reference path — it's a local
pytest tool hardcoded to the catalog's repo layout. A downstream project must
copy-paste it to validate a skill before applying for inclusion, the exact anti-pattern
the structural checks avoid.

## Solution / Scope (dependency order)

1. Decouple from repo layout: parameterize the skills dir, drop the `claude_eval`
   import, fix `pytest.ini`.
2. Package it (`pyproject.toml`, stable top-level import) so a downstream repo adds one
   dependency instead of copying.
3. Add workspace seeding (`Agent.write_file`) so code-acting-skill evals can place files.
4. Offline/stub agent mode (`BEHAVIORAL_BACKEND=stub`) for free wiring validation.
5. (Optional follow-up) reusable `behavioral-check.yml` workflow.
6. Keep amd/skills' own behavioral CI green.

First consumer / proof: the `review-code` skill (canonical: silogen/dev-tooling PR #233).

## Implementation Steps

**CURRENT PR SCOPE (#1+#2):**
- [ ] #1 Decouple layout (parameterize skills dir; drop `claude_eval` import; fix `pytest.ini`).
- [ ] #2 Add `pyproject.toml`; decide package/import name; make `from skill_eval import claude` work installed.

**FOLLOW-UP PR SCOPE (future):**
- [ ] #3 Port `Agent.write_file` seeding into the packaged harness.
- [ ] #4 DEPRECATED: stub backend scope removed; agent runs stay real/live; replace judge with deterministic BDD matchers.
- [ ] #5 (optional) `behavioral-check.yml` reusable workflow.
- [ ] #6 Verify amd/skills' own behavioral run + CI still green; update CONTRIBUTING.md if invocation changed.

**This PR completion:**
- [ ] Reinstate the `review-code` eval against the package as first consumer (deferred to follow-up).
- [ ] Open PR: `fredespi/skills` → `amd/skills`, base `main`, referencing EAI-7914.

## Decisions Made

**PR scope:** #1+#2 only (decouple + package); #3–#4 → follow-up PRs.

**Package/import name:** `skill-eval` (import: `from skill_eval import claude`).

**Skills-dir autodiscovery:** `skills/` first, then `.agents/skills/` as fallback when `SKILLS_DIR` unset.

**Behavior override:** Agent runs stay real/live; no stub agent. Replace LLM judge with **deterministic BDD-style assertions** (Given/When/Then) over observable evidence (transcript, tools, workspace files). Scope #4 (stub backend) is now superseded and DEPRECATED.

**LLM judge fate:** Keep as **explicit opt-in escape hatch** for genuinely fuzzy expectations; make deterministic matchers the default/encouraged path. Ship strong deterministic matcher vocabulary: `used_tool()`, `did_not_use_tool()`, `ran_command()`, `file_matches(path, regex)`, `output_contains()`, etc.

## Blockers

**BLOCKED (awaiting user):** User reviewing alignment of design proposal against EAI-7914 ticket scope. Draft ticket description update (rewriting scope #3 from stub-agent mode → deterministic BDD grading) prepared; awaiting user review and approval before updating Jira and proceeding to implementation stage.

## Work Log

### 2026-08-07
- Ticket WL-373 corrected on the dashboard: set active, added the durable
  `wt:amd-skills/feat-eai-7914-behavioral-harness-package` join tag.
- Created the `amd-skills-progress` worktree and this progress-branch WIP so the task
  renders as active work (worktree + branch already existed; full handoff at the worktree
  root's WIP-EAI-7914.md). No harness code changed yet — branch at upstream HEAD.
- **Decisions locked** via live session with fres:
  - PR scope: #1+#2 (decouple + package) in first PR; #3–#4 deferred.
  - Package name: `skill_eval`; import: `from skill_eval import claude`.
  - Autodiscovery: `skills/` then `.agents/skills/`.
  - **Major behavior pivot**: agent runs stay real/live; LLM judge replaced with deterministic BDD-style matchers (Given/When/Then) over transcript/tools/workspace evidence. Judge becomes explicit opt-in escape hatch. Stub backend scope (#4) DEPRECATED.
- Ready to begin technical design document for #1+#2 scope.

### 2026-08-08
- Technical design written and committed to worktree (WIP-EAI-7914.md).
- Locked decisions: package `skill-eval` → `from skill_eval import claude`; skills-dir autodiscovery (explicit arg → `$SKILLS_DIR` → `skills/` → `.agents/skills/`); BDD/deterministic grading redesign deferred to follow-up PR.
- WIP at stage 5 (design-approval gate) awaiting user approval to proceed to #1 implementation.

### 2026-08-10
- Aligned design proposal against EAI-7914 ticket scope; identified one divergence: ticket scope #3 asks for stub/offline agent mode, but design rejected that in favor of keeping agent runs live and replacing LLM judge with deterministic BDD grading.
- Drafted ticket description rewrite to resolve divergence (reframe scope #3 from stub-agent-mode → deterministic-Gherkin-grading); awaiting user review before updating Jira and proceeding to implementation.
