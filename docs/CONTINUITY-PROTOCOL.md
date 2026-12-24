# Continuity and Amnesia-Prevention Protocol

**Status:** Active operating standard  
**Owner:** PepeClaus maintainers  
**Canonical home:** `PepeClaus69/Pepe-Claus`  
**Last verified:** 2026-12-24 (UTC)

## Purpose

Prevent loss, invention, or drift of project knowledge across ChatGPT sessions, contributors, agents, repositories, and handoffs. This protocol treats conversational memory as a useful index—not as the authoritative project record.

## Source-of-truth hierarchy

When records disagree, use this order:

1. **Live repository state:** default branch, committed files, tags, releases, and commit history.
2. **Verification evidence:** successful CI, reproducible local test logs, signed checksums, and release artifacts tied to an exact commit.
3. **Canonical project records:** this repository's `docs/PROJECT-STATE.md`, release plans, architecture documents, and per-repository `AGENTS.md`/maintainer instructions.
4. **Conversation history and model memory:** context for intent, decisions, constraints, and unresolved questions. Never use a conversational claim to override a contradictory live repository fact.
5. **Assumptions:** must be labelled as assumptions and must never be reported as completed work.

A green workflow proves only the checks run by that workflow against the exact commit shown. It does not prove production readiness, security audit completion, or untested platforms.

## Required continuity procedure at the start of a work session

Before changing code or claiming progress:

1. Read this protocol and `docs/PROJECT-STATE.md`.
2. Confirm the active repository, default branch, latest commit, open PRs, tags/releases, and latest relevant CI run.
3. Read the target repository's README, architecture, security policy, contributor/agent instructions, and release checklist where present.
4. Retrieve relevant prior decisions when a user says "continue", "as before", "you should remember", or refers to previous work.
5. Compare memory against GitHub. Record conflicts; do not silently reconcile them.
6. Identify the requested outcome and acceptance criteria. Preserve user constraints: independently runnable, useful software; no prototypes presented as finished; no mandatory paid API, subscription, token holding, or hosted service for core functionality.
7. Establish a baseline commit and test state before editing.

## Required status vocabulary

Use these labels consistently:

- **Planned:** described in roadmap only; not implemented.
- **In progress:** code or artifacts exist, but acceptance criteria are incomplete.
- **Implemented:** code is committed; this alone does not mean verified.
- **Verified:** relevant tests/build checks passed on a named commit and environment.
- **Released:** a public version/tag and release record exist, with assets or a clearly documented source-only release.
- **Release candidate:** intended scope is implemented and verified, but publication or final acceptance remains.
- **Production-ready:** only after operational, security, compatibility, recovery, and documentation criteria have been met; never infer this from CI alone.
- **Blocked / unknown:** evidence is missing, contradictory, or inaccessible.

Every status statement must include a date or commit/run reference when practical. Separate "implemented" from "tested", "tested" from "released", and "released" from "production-ready".

## Commit and verification discipline

For every material change:

1. Make a focused commit with an informative message.
2. Run relevant lint, unit, integration, packaging, and platform checks.
3. Wait for CI to finish; inspect every matrix job, not just the workflow summary.
4. Record the commit SHA, workflow/run ID, matrix/platforms, and conclusion in the state ledger.
5. If any required job fails, mark the change unverified, inspect logs, fix, commit, and rerun.
6. Do not cite an older green run as proof for a newer commit unless the newer commit is exactly the tested SHA.
7. For releases, verify tag, release page, assets, checksums, and install/run smoke tests. A workflow artifact is not automatically a published GitHub Release.

## Handoff / session checkpoint format

At the end of a work session, update `docs/PROJECT-STATE.md` with:

- UTC timestamp and active branch/commit;
- repositories touched and exact commit IDs;
- features implemented in that session;
- tests actually run and their results;
- workflow IDs and platform matrix;
- releases/tags created (or explicitly none);
- unresolved failures, risks, scope mismatches, and known limitations;
- next concrete action, with acceptance criteria;
- any user decision still required.

Do not write vague entries such as "finished", "fully hardened", or "ready" without evidence.

## Amnesia / contradiction response

If memory is missing or contradictory:

1. Stop consequential edits and public readiness claims.
2. Reconstruct from GitHub and canonical docs using the hierarchy above.
3. Create a discrepancy entry with both conflicting claims, the evidence checked, and the resolution (or "unresolved").
4. Correct stale documentation only when the intended scope is clear. If scope itself is disputed, flag it for owner decision rather than silently changing the product.
5. Update the project-state ledger and add a regression check where practical (for example, a CI test that validates version metadata or release manifests).
6. Resume only from the verified state.

Never invent repository numbers, commits, tests, assets, releases, or completed capabilities. If a repository cannot be accessed, say so and mark its state unknown.

## Cross-repository rules

- The umbrella repository defines mission, principles, and the 12-project release sequence.
- Each technical repository owns its implementation, tests, release notes, and security limitations.
- The umbrella roadmap is not a substitute for a technical repository's shipped-feature list.
- Cross-repository integrations must use documented, versioned interfaces and explicit compatibility tests.
- A rename or change in project purpose must be reflected in the umbrella README, machine-readable `project.json`, and the technical repository README in the same change set or explicitly tracked as a pending alignment task.
- Community channels and token/community identity must not be represented as software ownership, required access, or an endorsement unless verified.

## Non-negotiable honesty checks

Before saying "ready for release", verify all of the following:

- [ ] Intended scope matches the roadmap and repository README.
- [ ] Clean install and quick start work on every claimed platform.
- [ ] Automated tests and relevant integration tests pass on the release commit.
- [ ] Package/source artifacts build and install.
- [ ] Security boundaries, threat model, and known limitations are documented.
- [ ] No secrets, local databases, credentials, or private user data are committed.
- [ ] Release notes, version, tag, assets, and checksums are consistent.
- [ ] No unresolved high-severity failures or contradictions remain.
- [ ] State ledger records exact evidence.

If any required item is unchecked, report the release as incomplete or a release candidate—not ready.

## Change control

This protocol is intentionally repository-native and portable. Any contributor or agent can follow it without ChatGPT, a proprietary model, or a hosted memory service. Update it through normal reviewed commits when the operating standard changes.
