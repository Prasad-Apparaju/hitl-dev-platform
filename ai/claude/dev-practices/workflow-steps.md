# Workflow Steps — Full Detail

Step-by-step reference for the 31-step HITL change workflow. The SKILL.md entrypoint has the summary; this file has the detail.

---

## Contents

- [Prerequisites](#prerequisites)
- [Steps 1–2: Requirements](#steps-12-requirements)
- [Steps 3–9: Design](#steps-39-design)
- [Recording Token Costs (optional — for mature teams and pilots)](#recording-token-costs-optional--for-mature-teams-and-pilots)
- [Steps 10–17: Build (TDD Cycle)](#steps-1017-build-tdd-cycle)
- [Steps 18–22: Verify](#steps-1822-verify)
- [Steps 23–24: Assess](#steps-2324-assess)
- [Steps 25–30: Ship](#steps-2530-ship)
- [Steps 30–31: Post-Ship](#steps-3031-post-ship)

## Prerequisites

Before the GitHub Issue step, ensure these artifacts exist:

| Artifact | New project | Brownfield |
|---|---|---|
| `docs/system-manifest.yaml` | Run `/hitl:architect-design-system` from your PRD | Run `/hitl:dev-start-brownfield` (maps codebase, generates manifest, runs architect review) |
| HLDs + LLDs | Produced by `/hitl:architect-design-system` | Produced by brownfield baseline sprint |
| `docs/03-engineering/testing/test-registry.yaml` | Created empty by `/hitl:architect-design-system`; populated as changes land | Populate during baseline sprint from existing test catalog |
| `docs/04-operations/incident-registry.yaml` | Starts empty; populated after each production incident | Seed during baseline sprint: "what broke in the last 6 months?" |

If you have not done this yet, run `/hitl:dev-start-from-prd`, `/hitl:dev-start-brownfield`, or `/hitl:dev-start-migration` — choose the one that fits your situation.

**Brownfield accuracy note:** The manifest and LLDs produced by the baseline sprint start at 55–75% accuracy and improve as changes correct each area. For the first several changes on a brownfield project, treat AI output from the Update Docs, AI Generates Tests (RED), and Generate Code (GREEN) steps as drafts requiring closer human review than on a well-established codebase.

---

## Steps 1–2: Requirements

**1. GitHub Issue**
Describe the change, root cause, and proposed solution. If no issue exists, create one with `gh issue create` before proceeding. Use `/pm/add-feature` for features or `/pm/report-bug` for bugs.

> **Brownfield:** PM skills apply identically once onboarded: `/hitl:pm-design-feature` and `/hitl:pm-add-feature` work the same way for new features on a brownfield project as on a greenfield one.

**2. Figma Review (conditional)**
If a Figma design exists, the PM or developer reads the Figma file directly and adds requirements, interactions, and visual specs into the GitHub issue. No command — this is a manual extraction step.

---

## Steps 3–8: Design

Impact analysis is not a numbered step. It runs at intake (`/hitl:dev-start-change`, which calls `/hitl:dev-apply-change`) and produces the plan these steps belong to: reads `system-manifest.yaml`, the test registry (`docs/03-engineering/testing/test-registry.yaml`) and the incident registry (`docs/04-operations/incident-registry.yaml`) to identify affected components, APIs, configs and dependencies; writes the impact record `.hitl/impact/<change_id>.yaml` and `.hitl/current-change.yaml` with change ID, tier, affected domains and source artifact paths. The phase-level token cost estimate (`token_tracking.estimated`) is written later, by `/hitl:architect-design-feature`; `roi-estimation.md` has the method.

**3. ROI Estimate (conditional)**
If the Impact Analysis effort estimate exceeds 1 day, record the ROI section in `.hitl/current-change.yaml` under `roi_estimate`: expected outcome (specific and falsifiable), baseline metric (measured now, not estimated), measurement plan, 30/90-day checkpoints, and `token_tracking.estimated.total_cost_usd` as the "AI dev tokens" cost line item. See `roi-estimation.md` for the template. Post a pointer comment on the GitHub issue: `gh issue comment <issue-number> --body "ROI estimate filed — see decision packet at \`docs/decisions/issue-<N>.yaml\`"`.

**4. Update Docs** — use `/hitl:dev-generate-docs`
Using the affected component list from `.hitl/current-change.yaml` (Impact Analysis) and Figma specs from Figma Review (if available): create or update HLD at `docs/02-design/technical/hld/<feature>.md` and LLD at `docs/02-design/technical/lld/<component>.md`. Update ADRs for any new design decisions. Architect must approve the HLD before LLD generation begins. LLD must be approved before implementation starts.

> **Brownfield:** If the LLD being updated was produced by the baseline sprint rather than a previous change, verify it against the actual code before using it as a code-generation source. Baseline-sprint LLDs are drafts: they may not yet reflect the true behavior of the component.

### 5a–5c: conditional design steps (activated by the impact record)

These appear in a plan only when the impact record activates them — a finding, or the human
declaring the change security-sensitive at intake (#102). Inactive, they are recorded as
`not_applicable` with the reason. Active, `sec_design` and `cve_audit` are `floor` at tier 3.

**4a. Baseline Measurement (conditional)** — use `/hitl:ops-measure-baseline`
Activated by an API surface or a data migration. Measure the current behaviour before changing it,
so "faster" is a number instead of a feeling.

**4b. Security Design Review (conditional)** — use `/hitl:dev-review-security`
Activated by a security-sensitive declaration or a data migration; a changed interface alone does not activate it (#108).
Threat-model the design while it can still change cheaply.

**4c. Dependency + CVE Audit (conditional)** — use `/hitl:ops-audit-dependencies`
Activated by a dependency change or a security-sensitive declaration. Know which published
vulnerabilities the version you are moving to carries.

**5. Update IaC**
Update IaC and verify the ops scripts. Using the IaC section of `.hitl/current-change.yaml` (Impact Analysis) and the LLD at `docs/02-design/technical/lld/<component>.md` (Update Docs): write Terraform/Kubernetes manifests, database migration scripts, rollback migrations, and deployment configs. Only if Impact Analysis identified IaC changes.

**Exit criterion — run `/hitl:ops-verify-scripts <change-ID> --level syntax` before moving to Test Case Planning.** This checks that every expected artifact exists on disk, passes syntax validation, and passes a dev dry-run. Do not start TDD (AI Generates Tests (RED)) with ops scripts that have never been validated — a broken migration discovered at the Build/Migrate/Apply/Deploy step costs significantly more to fix than one caught here.

For database migrations, also run the migration against the dev database and revert it to confirm the schema roundtrip works. Record `ops_scripts.verified_at` in `.hitl/current-change.yaml` before proceeding.

**6. Test Case Planning** — use `/hitl:qa-plan-tests`
Using the LLD at `docs/02-design/technical/lld/<component>.md` (Update Docs), incident registry, and test registry: QA queries incident history with `/hitl:qa-plan-tests` and contributes regression-required scenarios before the TDD cycle starts. The developer produces the full list of new tests, updated tests, removed tests, and regression tests. Each QA-contributed scenario must be acknowledged before the TDD cycle begins. Record the test plan in `.hitl/current-change.yaml` under `tests.plan`. The issue is not the home for the test plan — it lives in the context file and decision packet.

> **Empty incident registry (new project or no incidents logged yet):** Skip the incident history query. Record the test plan from the LLD alone and note "incident registry empty" in `.hitl/current-change.yaml`. The registry will accumulate entries as production incidents occur.

**7. Training Plan Stub (conditional)**
If the change introduces a new architectural pattern, external system, framework, ML/AI technique, or significant mental-model-changing refactor: draft a stub at `docs/03-engineering/training/<capability>.md`. Triggers: new architectural pattern, new external system, new framework, new ML/AI technique, or a significant mental-model-changing refactor. New endpoints, bug fixes, and preserving-the-model refactors do not require a training plan.

**8. Package Decision Packet** — use `/hitl:architect-design-feature`
Architect assembles `docs/decisions/issue-<N>.yaml` (one per slice) using `ai/shared/templates/decision-packet-template.yaml`. Fields: issue number, affected domain from `system-manifest.yaml`, LLD path from Update Docs, IaC plan from Update IaC, test plan from Test Case Planning, training stub path from Training Plan Stub if applicable. Constraint: each packet must touch exactly one manifest domain — if two slices would modify the same domain, they are sequential, not parallel. Architect reviews each packet, sets `approvals.architecture: approved` in `.hitl/current-change.yaml`, then hands one packet per slice to each assigned developer. `/architect/design-feature` runs the Impact Analysis through Package Decision Packet steps as a single guided session including slice decomposition and packet generation. When the code lives in another repository, that repository's change names this one as its `docs` partner (`linked_changes`, see `shared/linked-changes.md`) and its build waits for this packet's approval.

---

## Recording Token Costs (optional — for mature teams and pilots)

Token-cost tracking is a calibration layer, not a baseline requirement. Teams that are just adopting the process should skip this step until the workflow itself is running smoothly. Once established, it produces the data that makes ROI estimates credible and lets teams identify which workflow phases are disproportionately expensive.

If your team is tracking costs: at the end of each Claude Code session, Claude Code displays the session cost. Record it in `.hitl/current-change.yaml` under `token_tracking.actual.sessions`:

```yaml
token_tracking:
  actual:
    sessions:
      - date: "YYYY-MM-DD"
        steps_covered: [10, 11, 12]   # which workflow steps ran this session
        cost_usd: 0.52                # from Claude Code session summary
```

Do this before closing the session — the summary is not persisted anywhere else. Sum all session costs to get `token_tracking.actual.total_cost_usd`.

**8a. Verification Review (Design)** — use `/hitl:dev-verification-review`
An independent reviewer in a clean context is given a checklist built from the requirement and the design's own claims, runs what can be run, and returns one page: a table of checks and at most five ranked points. What failed is put to you before anything is fixed, and the review record is written for the release gate. Ceremony: worth doing, never blocks shipping.

---

## Steps 9–16: Build (TDD Cycle)

> Use the `/hitl:dev-tdd` skill for the AI Generates Tests (RED), Tests Improve the Design, and Generate Code (GREEN) steps. See `tdd-design.md` for the conceptual background.

**9. AI Generates Tests (RED)** — use `/hitl:dev-tdd`
Developer passes the LLD path from the decision packet to `/hitl:dev-tdd`; an LLD approved in another repository is a pinned reference `owner/repo@<commit>:<path>`, and a `docs` partner that is not yet approved stops the step (`shared/linked-changes.md`). The skill reads `docs/02-design/technical/lld/<component>.md` (Update Docs) and `system-manifest.yaml` directly — it does not read the decision packet file itself. Generates maximum test coverage: happy paths, error paths, edge cases, preconditions, boundary entities, contract compliance from manifest facade APIs. Writes test files to `tests/`. Registers each test in `docs/03-engineering/testing/test-registry.yaml`. No implementation code exists at this point.

**10. Human Reviews Tests** — use `/hitl:qa-review-tests`
QA (or developer on small teams) reads the same LLD (`docs/02-design/technical/lld/<component>.md`, Update Docs) and queries the incident registry to identify gaps in the generated tests. Adds edge cases AI missed, adds integration scenarios from domain knowledge, removes trivial or wrong tests. Updates `docs/03-engineering/testing/test-registry.yaml` for every test added or removed. If QA ran `/hitl:qa-plan-tests` at design time, verify those scenarios are present before approving.

> **Empty incident registry:** Skip the incident registry query. Add edge cases from domain knowledge and LLD review alone.

**11. Tests Improve the Design** — use `/hitl:dev-tdd`
`/hitl:dev-tdd` analyzes the test files in `tests/` against the LLD at `docs/02-design/technical/lld/<component>.md`. For each test that covers behavior the LLD does not describe, proposes a specific LLD update. LLD is updated at the same path before any code is written. If LLD changes are significant, architect re-reviews and confirms before proceeding.

**12. Verify RED**
Run the full test suite. All new tests must fail (no implementation exists). If any new test passes: either fix the test (it is wrong) or remove it (LLD already describes existing behavior). Resolve all ambiguities before proceeding — a passing test before implementation means the spec is unclear or redundant.

**13. Generate Code (GREEN)** — use `/hitl:dev-tdd`
`/hitl:dev-tdd` reads the failing test files in `tests/`, the updated LLD at `docs/02-design/technical/lld/<component>.md` (Tests Improve the Design), `system-manifest.yaml`, and `CLAUDE.md`. Generates the simplest implementation that makes all failing tests pass. Does not anticipate future requirements.

**14. Verify GREEN**
Run the full test suite (new + existing). All must pass. If existing tests fail: regression — fix the regression and re-run Generate Code (GREEN) before proceeding. Do not proceed with a broken existing test suite.

**15. Refactor**
Simplify passing code. Remove duplication, improve naming. Rerun tests after each change. Done when no further simplification is possible without breaking a test. Do not introduce new behavior during refactor.

**16. Convention Checks** — use `/hitl:dev-check-conventions`
Run `semgrep scan --config .semgrep/ --error` and manifest drift check against `convention-checks.yaml`. Exit criterion: zero violations. Fix all violations before proceeding. Do not defer to CI — catching here avoids a failed CI run.

---

### 8a / 16a: offer a verification review (optional)

At the end of Design (`9a`, after the decision packet) and at the end of Build (`17a`, after the
convention checks), **offer** an independent verification review before moving on. These are
`ceremony` steps: ask once, accept the answer, do not ask again in the same step.

> Design's done: want a verification review before we build? About ten minutes, runs in the
> background while you keep working, and it looks for reasons this is wrong rather than reasons
> it's right. Or skip it and I'll note that we did.

Say one extra sentence when the change is destructive, irreversible, touches data the user cannot
recover, or rests on an assumption about someone else's behaviour — that last class is where this
pays best. Then drop it.

Accepted → `/hitl:dev-verification-review`. Declined → record it as an ordinary skip with a name and
the reason in their words. Detail in `shared/verification-review.md`.

## Steps 17–21: Verify

**16a. Verification Review (Code)** — use `/hitl:dev-verification-review`
The same checklist review, run against the code once the TDD cycle is complete and before the review rounds. Ceremony: worth doing, never blocks shipping.

**17. Code Review Round 1** — use `/hitl:dev-review-lld-adherence`
Uses the `spec-conformance-reviewer` agent. Reads implementation files plus the LLD at `docs/02-design/technical/lld/<component>.md` (Tests Improve the Design) and `system-manifest.yaml`. Reviews: structure, security, LLD adherence, naming conventions. Fix all CRITICAL and HIGH findings before proceeding. MEDIUM findings are documented for Round 2.

**18. Code Review Round 2** — use `/hitl:dev-review-lld-adherence`
Uses the `spec-conformance-reviewer` agent. Reads implementation files, test files in `tests/`, and the test plan from `.hitl/current-change.yaml` (Test Case Planning). Reviews: edge cases, regressions, test quality, and completeness against the test plan. Fix all findings. Rerun full test suite after fixes.

**18a. Architect Code Review** — use `/hitl:architect-review-code`
Creates the GitHub PR and requests the architect's review. The PR description includes: issue link, LLD path, decision packet path, AI findings carried forward from rounds 1 and 2, and a 7-item judgment checklist for the architect to complete on GitHub. The architect reviews on GitHub using line comments and the review UI — not in the Claude session.

The checklist covers: (1) business logic — does the code solve the right problem, not just satisfy the spec? (2) architectural consistency — is this consistent with how similar problems are solved elsewhere? (3) domain boundary integrity — no code reaches into another domain's internals? (4) hidden coupling — shared mutable state, implicit ordering, timing assumptions not in the LLD? (5) complexity — could this be simpler? (6) naming — do names communicate intent to a future reader? (7) error handling — failures diagnosable from logs; errors surfaced correctly?

The architect approves or requests changes on GitHub. Revisions are classified by severity: Minor (naming, simplification) → return to Refactor; Significant (logic, structure, domain violation) → return to Generate Code (GREEN); Design change (fundamental approach wrong) → return to Tests Improve the Design. The outcome is recorded in `.hitl/current-change.yaml` under `approvals.architect_code_review` and posted as a GitHub issue comment. **The PR is not merged here — merging happens at Build/Migrate/Apply/Deploy.**

**19. Rerun Tests**
Confirm no regressions from review fixes. All tests must pass.

**20. Reconcile Docs**
Compare implementation against the LLD at `docs/02-design/technical/lld/<component>.md`. If they diverge, make the decision explicit. A docs change with `code` partners folds its PRD delta only when `python3 ci/linked/linked.py need code-merged` is satisfied; folding earlier is asked and recorded as `fold_before_partners` (`shared/linked-changes.md`).
- **Implementation reveals a better design** → update the LLD using `/hitl:dev-generate-docs`, have architect confirm, document decision in PR description or ADR
- **Implementation drifted from the intended design** → fix the code, rerun the Code Review Round 1 through Rerun Tests steps
Never silently normalize drift.

**21. QA Post-Handoff Verification** — use `/hitl:qa-verify-quality`
Developer has delivered a stable build with all tests passing and docs reconciled (Reconcile Docs). QA runs independent verification against the running build: verify each acceptance criterion, run exploratory tests beyond the happy path, and probe failure modes from the incident registry. If any AC fails or a blocking defect is found, QA runs `/hitl:qa-report-defect` and sets `approvals.qa: blocked` in `.hitl/current-change.yaml`. Promotion to Assess is blocked until QA lifts the block.

> **Empty incident registry:** Skip the failure-mode probe from incident history. Run exploratory tests based on the acceptance criteria and LLD edge cases instead.

---

## Steps 22–23: Assess

**22. Downstream Impact Brief** — use `/hitl:dev-impact-brief`
`/hitl:dev-impact-brief` reads `.hitl/current-change.yaml`, `git diff main...HEAD`, `system-manifest.yaml`, incident registry, and test registry. Produces a 5-section brief. Section 5 contains the rollout strategy draft including risk tier and go/no-go criteria.

> **Empty incident registry:** `/hitl:dev-impact-brief` will produce section 5 without historical failure context. The rollout strategy draft will be based on the change's risk tier alone: ops should add manual go/no-go criteria to compensate for the missing incident signal.

**23. Risk-Rated Rollout Plan** — use `/hitl:ops-review-release`
Ops reads the rollout strategy from the Downstream Impact Brief's section 5 and the incident registry for the affected domains. Reviews and approves canary tier and go/no-go criteria, or adjusts them. The approved plan must exist; it will be added to the open PR description at the Verify PR Completeness step.

> **Empty incident registry:** Base the canary criteria on the change's risk tier and known failure modes from the LLD rather than historical incidents. Flag this in the rollout plan: "No incident history available: criteria are forward-looking only."
>
> **First release (no prior version in production):** Canary over existing traffic is not possible. Use a direct deploy with a manual smoke-test gate: deploy to staging, run the acceptance criteria from the PRD (FR-<ID> linked in the issue), then promote to production. "Rollback" means tearing down the deployment; there is no prior version to restore. Document this explicitly in the rollout plan.

---

## Steps 24–28: Ship

**24. Verify PR Completeness**
The PR was created at the Architect Code Review step. This step confirms it contains all required artifacts before proceeding to integration verification. Check that the PR description includes: issue link, HLD/LLD paths (`docs/02-design/technical/`), IaC from Update IaC, implementation code, test files from `tests/`, decision packet (`docs/decisions/issue-<N>.yaml`, Package Decision Packet), impact brief (Downstream Impact Brief), and the approved rollout plan (Risk-Rated Rollout Plan). If any are missing, add them to the PR description now. Also copy `token_tracking.actual` from `.hitl/current-change.yaml` into `docs/03-engineering/costs/token-cost-registry.yaml` and recompute the aggregate block.

**25. Integration Verification** — use `/hitl:architect-verify-traceability`
Lead runs each slice E2E and verifies cross-slice composition: do the slices integrate correctly when all are deployed together? Also verifies the traceability chain for each slice: GitHub issue → design PR merged → implementation matches LLD → test files cover the spec → impact brief complete → rollout plan approved. Signs off or sends back with findings.

**26. Figma Comparison (conditional)**
If Figma design exists, lead compares running implementation to the Figma spec from Figma Review screen by screen. Lists and resolves all differences. Exit criterion: zero unresolved differences before merge.

**27. Build, Migrate, Apply, Deploy**
Build, migrate, apply IaC, configure observability and deploy. Ops executes this sequence — each step gates the next. A `provider` partner in another repository must be merged and deployed to the target environment first (`shared/linked-changes.md`):

1. **Database backup** (`/hitl:ops-backup-database backup <change-ID>`) — required before any migration; always creates a labeled, verified snapshot recorded in `.hitl/current-change.yaml`. Skip if no migrations exist.
2. **Database migrations** (`/hitl:ops-migrate-database`) — conditional; only when the change includes migrations. Delegates backup verification to Step 1, runs dry-run, requires explicit `MIGRATE` confirmation, applies, verifies schema. Must complete before app deploy.
3. **Apply IaC** (`/hitl:ops-apply-iac`) — conditional; only when infrastructure changes exist. Dry-run first, applies with explicit `APPLY` confirmation, destructive changes require `CONFIRMED`.
4. **Observability setup** (`/hitl:ops-setup-observability`) — **required gate for all Tier 2+ changes**. Creates dashboards and alerts for every go/no-go criterion in the rollout plan. Verifies alert routing to on-call. `/hitl:ops-deploy` will refuse to run if `observability.status: configured` is not set.
5. **Build** (`/hitl:ops-build`) — verifies CI passed, confirms artifact digest, runs health/smoke checks.
6. **Deploy** (`/hitl:ops-deploy`) — reads artifact and rollout plan, confirms deployment configuration with operator, executes deployment, runs post-deployment verification. Checks all gates are complete (backup, migrations, IaC, observability) before proceeding.
7. **Canary monitoring** (`/hitl:ops-monitor-canary`) — at each promotion step, reads observability data and produces a go/no-go recommendation; human makes the final call
8. **Close the change** — once the PR is merged and the deploy is verified, set the top-level `status: merged` in `.hitl/current-change.yaml`. This is the terminal state: the session gate treats a merged change as inactive, so the next change on the branch goes through intake instead of inheriting this one. Leaving the status un-set is how a stale change file lingers on `main`.

Remaining slices that have not yet merged must rebase against main and rerun the Convention Checks through Code Review Round 2 steps before their own merge.

> **First release:** Follow the direct-deploy plan approved at the Risk-Rated Rollout Plan step. Skip `/hitl:ops-monitor-canary`: run the smoke suite manually. Observability setup is still required even on first release.

**27a. Penetration Test (conditional)** — use `/hitl:ops-pentest`
Activated with the security steps (4b). `floor` at every tier once active: skipping it is a
risk-accepted decision by the accountable role with a waiver, never a rule's.

**28. Promote or Rollback**
At each canary step, verify all go/no-go criteria from the approved plan (Risk-Rated Rollout Plan). If all met: promote to next tier. If any fail: pause and investigate before deciding — do not roll back automatically on noise. Lead makes the final call.

- **To promote:** continue deployment per the rollout plan steps
- **To roll back:** run `/hitl:ops-rollback` — assesses side effects (including data written since deployment), presents rollback plan, requires `ROLLBACK` confirmation. If a database migration ran and has no rollback migration, it delegates to `/hitl:ops-backup-database restore` to restore from the pre-migration snapshot.
- **After final promotion — required for all Tier 2+ changes:** run `/hitl:ops-post-deploy-monitor <change-ID>`. Soak duration is risk-scaled: Low 1h (check every 30m), Medium 4h (every 1h), High 12h (every 2h), Critical 24h (every 4h). The change is **not complete** until this produces a STABLE verdict. A WATCH verdict requires a follow-up check. A ROLLBACK verdict triggers `/hitl:ops-rollback`.

**Retire the change's working artifacts here**, once the soak returns STABLE. This is the last step that needs them, and nothing after it does — the 30- and 90-day ROI checks read `roi_estimate`, which lives in the ADR's Actual Outcome by then.

```bash
git rm -q --cached .hitl/current-change.yaml 2>/dev/null || true
rm -f .hitl/current-change.yaml
git rm -q --cached .hitl/*.md 2>/dev/null || true      # handoff notes, next-steps, review briefs
```

**Do not touch `.hitl/skip-ledger.yaml`.** It is the durable cross-change record (CR-10) and must survive every change — it is what lets a later change in the same area resurface what this one lightened.

Why retire rather than archive: the change file is one-per-active-change and the next intake overwrites it, so keeping copies on `main` accumulates state nobody reads while the real history is already in git. Handoff prose is working material for the branch it was written on. Leaving both behind is how a `.hitl/` directory fills with a project's worth of dead context — and how two in-flight branches end up conflicting on a file neither developer edited by hand.

If rollback was performed: re-open the issue, investigate root cause, and re-run from the Verify PR Completeness step.

> **First release:** There is no prior version to restore. If the smoke-test gate fails, tear down the deployment and treat the failure as a blocking defect: open a GitHub issue, fix it, and re-run from the Verify PR Completeness step.

---

## Steps 29–31: Post-Ship

**29. Closing Retrospective** — use `/hitl:dev-retro`
Write the closing retrospective for the change: what happened, what is still open, and how the sizing turned out. Reads the change file, the impact record and the review records; collects nothing new. Lands locally in `.hitl/retro/` as one file named after the change id, publishes nothing, and needs no approval. `floor` at every tier: it is what corrects the sizing rules, so a lightened plan that skips it leaves the rules unfixed for the next change in the same area.

**30. 30-Day ROI Check (conditional)**
Only if the ROI Estimate step was done. Reads expected outcome and baseline metric from `.hitl/current-change.yaml` under `roi_estimate`. Developer + lead assess whether the metric is moving in the right direction. Also check whether `token_tracking.actual.total_cost_usd` was within 50% of estimated — if not, add a note to the cost registry entry explaining the variance. See `roi-estimation.md` for the review template.

**31. 90-Day ROI Check (conditional)**
Only if the ROI Estimate step was done. Reads `roi_estimate` from `.hitl/current-change.yaml` and 30-day findings from the 30-Day ROI Check. Lead + PM compare actual vs estimated ROI. Update ADR at `docs/02-design/technical/adrs/` with an Actual Outcome section. Review `docs/03-engineering/costs/token-cost-registry.yaml` aggregate block — if 5+ entries exist, apply the optimization signals from the registry template. See `roi-estimation.md`.

---

## The `release` workflow — publishing a version to users

A different workflow from the one above. Use it when the change **is** the act of shipping, not
building. Twelve steps; the ones with teeth are marked.

| # | Step | What it means |
|---|---|---|
| 1 | `rc_scope` | What is in this release. `git log <last-tag>..HEAD` — read it, do not guess from memory |
| 2 | `changelog` | Write the notes from that scope. Verify every claim against the tree; a release note is a promise |
| 3 | `version_bump` | Patch for fixes, minor for new capability. Bump in one place only |
| 4 | `gates` | **floor** — `/hitl:dev-validate`. Tests, lint, and anything else that fails fast, before anyone spends time reviewing |
| 5 | `adversarial_review` | **floor** — `/hitl:dev-verification-review`. Independent, checklist-driven, run against the exact code being shipped; the step keeps its key from when it was adversarial |
| 6 | `resolve_findings` | **floor** — fix every CRITICAL and HIGH, or accept it with a name against it. Fixing moves the code, so re-review: that is a new round |
| 7 | `build` | Package it. Keep build output out of the tree, or `.gitignore` it before you start |
| 8 | `publish` | **floor** — the irreversible one. Your publish script must run the gate and refuse on a non-zero exit; nothing else in HITL can stop you here. Run every validator that reads the change file, not only the review gate: the skip-ledger validator too, or a record one accepts and the other refuses ships |
| 9 | `tag` | Tag the source at the published commit |
| 10 | `install_verify` | **floor** — install the published artifact into an isolated configuration nobody has used (for a Claude Code plugin, a fresh `CLAUDE_CONFIG_DIR`) and exercise its *behaviour*. "The version number is right" is not verification, but it is the first thing to read |
| 11 | `announce` | Tell the people affected, in their terms, not yours |
| 12 | `retire` | Retire the change file. A finished change left active blocks the next person |

**The order matters and the first `gates` run will be red.** It runs before the review exists, by
design — fail fast on tests before spending ten minutes on a review. Run it again after
`resolve_findings`; the last thing before `publish` must be green.

**What actually stops a bad release is step 8.** Everything above it is instructions a model
follows; only a check wired into the script that publishes cannot be walked past. If your project
publishes with a script, add the gate to it:

```bash
python3 ci/adversarial/check_review.py || exit 2
python3 ci/first-pass/check_skips.py .hitl/current-change.yaml || exit 2
```

The gate has one escape, and it is visible: a skip of `adversarial_review` with `ack_by` and a
`waiver_ref` into `.hitl/waivers.yaml` lets the release through and prints `REVIEW_WAIVED` with the
name and the reason at publish time. A waiver has a `revisit` date; the failure mode of a waiver is
not being refused, it is being forgotten.

If it publishes some other way, the gate has to go there instead. A gate that is not on the
publishing path is documentation.
