# Build Skill From Intake

This file is the end-to-end workflow an agent follows to build a skill from intake.

## Goal

Convert a repository created from this template into a standalone agent skill repository. The user supplies raw material in `.intake/`; the agent performs the skill design, repository rewrite, validation, cleanup, and release preparation.

## Why This Workflow Exists

The user should not need to understand skill architecture, frontmatter semantics, reference splitting, plugin packaging, or release hygiene. Those are agent responsibilities.

The workflow exists to preserve the user's domain intent while converting it into a form another agent can use later. The end product is not a transcript of the intake. The end product is a durable operating procedure packaged as a skill.

## Goal Stack

### Global Goal

Create a standalone repository that can distribute and maintain one high-quality agent skill.

Purpose: Agent skills are only useful when they survive transfer across time, agents, hosts, and changing context.

### Communication Goal

Guide the bootstrap agent from unstructured intake to a clean maintained repository without requiring the user to write a specification.

Purpose: Intake is often indirect. The agent must infer the useful workflow, preserve reasoning, and record assumptions so later maintainers can judge whether the inference still holds.

### Task Goal

Build the skill product, rewrite the repository around it, validate it, and remove bootstrap scaffolding.

Purpose: The generated repository should be understandable on its own and should not require future agents to reconstruct the bootstrap process.

## Operating Values

- User effort is concentrated in `.intake/`; agent effort handles structure, synthesis, and packaging.
- The final repository matters more than preserving the template's original files.
- Rationale should travel with maintenance instructions when it affects future decisions.
- Raw intake is evidence, not automatically publishable content.
- A skill should teach a reusable capability, not archive everything the user provided.
- Validation should catch mechanical errors, while docs should support human and agent judgment.

## Local Judgment Rules

When intake conflicts, prefer repeated user intent, high-quality examples, and explicit source documents over one-off notes. Record unresolved contradictions instead of silently choosing when the choice affects skill behavior.

When the user provides too much material, select what helps the future agent perform the task. Move durable concepts into references, summarize context in docs, and exclude redundant or private material.

When a template rule and the generated skill's local needs conflict, preserve the higher-level goal: a clean, portable, maintainable skill repository. Document the reason for deviations.

## Communication Model

This file is a bootstrap directive. Its recipient is an AI coding agent working in a newly cloned template repository. Its output is not a single file; its output is a clean skill repository ready for maintenance and release.

## Required Reading

Read these files before changing the repository:

- `AGENTS.md`
- `.template/bootstrap/intake-adequacy-and-resolution.md`
- `.template/bootstrap/research-and-evidence.md`
- `.template/bootstrap/theory-context.md`
- `.template/bootstrap/skill-quality-standard.md`
- `.template/bootstrap/cross-intelligence-communication.md`
- `.template/bootstrap/repository-shape.md`
- `.template/bootstrap/release-packaging.md`
- `.template/bootstrap/cleanup-and-boundaries.md`
- `docs/BOOTSTRAP-WORKFLOW.md`
- `.intake/README.md`

## Phase 0: Intake Adequacy And Resolution

Before skill design, determine whether `.intake/` contains enough evidence to build a transferable skill.

Use `.template/bootstrap/intake-adequacy-and-resolution.md` for the full procedure. The agent must assess the skill goal, activation boundary, core workflow, required inputs, expected outputs, safety constraints, verification method, and maintenance risks.

### Research Before The Readiness Decision

Use [Research And Evidence](research-and-evidence.md) to verify the open questions that affect construction. Search for primary documentation when the workflow depends on external behavior, and review versioned source and focused tests where they can clarify the actual behavior. When the skill performs publication or has a target delivery channel, record both applicable publishing workflows and their verification steps before treating them as supported. Link the research index or reused evidence from the readiness assessment.

If intake is adequate, record the assessment and continue to Phase 1.

If intake is missing build-critical evidence, resolve the gap through extraction, inference, safe discovery, scoped experiments, scope narrowing, minimal human clarification, or a documented stop. Do not replace `skills/placeholder-skill/SKILL.md` until the build readiness gate passes and the agent's understanding is confirmed with the user.

Required temporary artifacts:

- `.template/state/intake-assessment.md`
- `.template/state/intake-resolution-plan.md` when resolution work is needed
- `.template/state/build-readiness.md`

Durable evidence created during resolution belongs under `.intake/`. Temporary bootstrap reasoning belongs under `.template/state/`.

Rationale: Users may start with empty intake, a short idea, rough examples, or a request for exploration. The agent should preserve user convenience without inventing a skill from unsupported assumptions.

## Phase 1: Intake Inventory

Inspect every file under `.intake/`. Record the file types, apparent topics, source quality, contradictions, missing information, and private or unsafe material.

Do not require the user to provide a formal specification. If the material is messy, infer the intended skill from repeated tasks, examples, vocabulary, source documents, and desired outputs.

Rationale: Intake is the user's cognitive dump, not a schema. The agent's job is to externalize the tacit skill hidden in the material and make the implicit workflow explicit.

## Phase 2: Skill Design

Create a temporary design note in `.template/state/skill-design.md` while bootstrap mode is active. The note should answer these questions:

- What task will the skill help an agent perform?
- Who is the expected user?
- Which prompts should activate the skill?
- Which prompts should not activate the skill?
- What workflow should the skill teach?
- Which intake material belongs in `SKILL.md`?
- Which intake material belongs in `skills/<name>/references/`?
- Are scripts, templates, assets, or test fixtures needed?
- What assumptions did the agent make?
- What should future maintainers review periodically?

The design note is temporary. Move durable architecture information into `docs/ARCHITECTURE.md` before cleanup.

Rationale: The design note gives the bootstrap agent a place to reason before committing to permanent files. Durable decisions move into docs because future maintainers need the why, not the temporary scratchpad.

Before Phase 3, confirm this design synthesis with the user. Present the skill candidate, goal, activation and non-activation boundary, workflow outline, and key assumptions, and ask the user to confirm or correct them. See the alignment confirmation step in `.template/bootstrap/intake-adequacy-and-resolution.md`. Do not begin construction until the direction is confirmed.

Rationale: The agent has now synthesized a design from intake and its own inferences. Confirming the direction before construction keeps the skill aligned with the user's intent and makes a correction cheap relative to rebuilding.

## Phase 3: Build The Skill Product

Choose the final portable skill name, rename `skills/placeholder-skill/` to `skills/<name>/`, and build the runtime product there.

`skills/<name>/SKILL.md` is the canonical skill entry point, and its frontmatter name must match its directory. Keep it concise enough to load into an agent context. Move detailed runtime material into `skills/<name>/references/` and maintenance fixtures into root `tests/fixtures/`.

Use this layout when useful:

```text
skills/
`-- skill-name/
    |-- SKILL.md
    |-- references/
    |-- scripts/
    `-- assets/

tests/
|-- fixtures/
`-- evals/
```

Do not create empty folders unless they clarify the intended structure or contain `.gitkeep`.

Rationale: Skills use progressive disclosure. `SKILL.md` should carry activation-critical guidance, while references carry detail that should load only when needed.

## Phase 4: Build Repository Documentation

Rewrite repository documentation for the generated skill.

Required files:

- `README.md`
- `docs/QUICKSTART.md`
- `INSTALL.md`
- `docs/GITHUB-CLI.md`
- `docs/GITHUB-CLI-DELIVERY.md`
- `docs/INSTALL.md` as a compatibility pointer to root `INSTALL.md`
- `docs/ARCHITECTURE.md`
- `docs/TESTING.md`
- `docs/THREAT-MODEL.md`
- `docs/RELEASING.md`
- `docs/VERSION.md`
- `CHANGELOG.md`

The root README must describe the generated skill, not this template. It should be understandable without reading `.template/`.

Rationale: The README becomes the public orientation document for humans and agents. If it still explains the template, the repository has not truly entered maintenance mode.

## Phase 5: Rewrite Agent Instructions

Replace the bootstrap `AGENTS.md` with a maintenance-mode `AGENTS.md`.

The new file must:

- Name the generated skill repository.
- State the maintenance goal in the summary.
- Identify `skills/<name>/SKILL.md` as the canonical skill entry point.
- Identify `tests/fixtures/` as maintenance evidence that must remain outside runtime delivery.
- Require `tests/evals/cases.json` to register maintained activation, workflow, verification, and applicable adversarial cases.
- Route behavior and security-sensitive changes to `docs/TESTING.md` and `docs/THREAT-MODEL.md`.
- Keep the canonical runtime map and `tests/fixtures/agent-surface-contract.json` synchronized with the generated skill tree and maintenance instructions.
- Route requests to update the skill to a focused direct reference that checks source metadata and uses folder targeting when needed.
- Define any specialized terms with entity-bias risk.
- Tell agents how to update references, fixtures, docs, packaging, and release notes.
- Tell agents which validation commands to run.
- Avoid references to `.template/`.

Rationale: `AGENTS.md` is the future maintenance control plane. It must carry enough purpose and local reasoning for future agents to update the skill without reviving bootstrap assumptions.

## Phase 5B: Rewrite GitHub Community Files

Rewrite public GitHub maintenance files for the generated repository.

Required files to review:

- `CONTRIBUTING.md`
- `SUPPORT.md`
- `SECURITY.md`
- `.github/CODEOWNERS`
- `.github/FUNDING.yml`
- `.github/copilot-instructions.md`
- `.github/ISSUE_TEMPLATE/`
- `.github/DISCUSSION_TEMPLATE/`
- `.github/PULL_REQUEST_TEMPLATE.md`

Remove or replace TechSpokes-specific ownership, funding, support, and discussion language unless the generated repository is intentionally maintained by TechSpokes.

Rationale: these files govern how the public repository is maintained. A generated skill repository needs its own ownership and support process.

## Phase 5C: Install Generated Skill Workflows

Replace template-safe workflows with generated skill workflows.

Actions:

- Copy `.template/generated/.github/workflows/ci.yml` to `.github/workflows/ci.yml`.
- Copy `.template/generated/.github/workflows/release-draft.yml` to `.github/workflows/release-draft.yml`.
- Delete `.github/workflows/template-ci.yml`.
- Delete `.github/workflows/template-release-draft.yml`.
- Update workflow names, release title logic, and package commands if the generated skill needs a different process.

Rationale: template-owned workflows are for template maintenance, not generated repositories. Generated skill repositories need their own release automation after the placeholder skill is replaced.

## Phase 6: Package And Validate

Update package manifests in `packaging/`.

Run:

```bash
npm run validate
```

When release packaging is needed, run:

```bash
npm run package -- vX.Y.Z
```

Use the actual version tag instead of `vX.Y.Z`.

Rationale: Packaging is where private intake and bootstrap files can accidentally leak. Validation protects the boundary between construction material and runtime skill artifacts.

## Phase 7: Bootstrap Cleanup

Convert the repository to maintenance mode after the generated skill is accepted.

Required cleanup:

- Rewrite the root `AGENTS.md` from `.template/generated/AGENTS.md`, replacing every placeholder with the generated skill's actual maintenance contract.
- Install `.template/generated/.github/instructions/writing.instructions.md` and adapt it only when the generated domain needs narrower prose rules.
- Rewrite `docs/FEEDBACK.md` and the skill-run feedback form for the generated repository, then route durable feedback through GitHub Issues.
- Harden the repository as described in `.template/bootstrap/cleanup-and-boundaries.md`.
- Delete `.template/`.
- Rewrite `README.md` for the generated skill.
- Keep `.intake/README.md` if future raw update intake is useful.
- Remove raw intake files when they should not remain in source control.
- Ensure release packaging excludes `.template/` and `.intake/`.

Use `.template/bootstrap/cleanup-and-boundaries.md` for the full handoff, including repository hardening, community file rewrites, maintenance instructions, and issue-centered feedback routing.

Rationale: Cleanup converts the repository's identity. Before cleanup, the repository is a skill factory. After cleanup, it is the skill.

## Completion Criteria

The repository is complete when a future agent can maintain and release the generated skill without knowing this repository came from a template.
