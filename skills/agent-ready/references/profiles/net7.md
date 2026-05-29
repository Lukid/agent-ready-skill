# Profile: `net7`

Org customization overlay for **Net7 / NetSeven** projects. Activated with `--profile net7` or a `.agent-ready/profile` marker file whose single line is `net7`. This file is a **self-contained overlay** applied on top of the canonical model in [`../scoring.md`](../scoring.md) — see its "Profiles (org customization layer)" section for precedence, selection, and invariants. Nothing here is duplicated into the base rubric or the sync-contract sites.

Net7 builds public-administration (PA) and cultural-heritage projects: WordPress **Bedrock+Sage**, Drupal, Laravel, Python, Node/React. Repos live primarily on a self-hosted **GitLab** (`gitlab.netseven.it`), sometimes GitHub or other GitLab instances. Content is **Italian-first**. Accessibility (WCAG / AgID) is a legal requirement, and **OpenSpec** is the spec-driven workflow.

This overlay does **not** depend on or reference any external workspace; it is independent and accepts that accessibility and spec coverage may also be addressed by other tooling.

---

## 1. Defaults

Applied unless an explicit flag or repo evidence overrides them (precedence: canonical → profile → explicit flag / detection):

- **CI platform** → **GitLab CI** (`.gitlab-ci.yml`). `fix`/`init` emit a GitLab pipeline by default. **Detection override**: if the repo already has `.github/workflows/` *or* the git `origin` host is `github.com`, emit GitHub Actions instead; if origin is a GitLab host (incl. `gitlab.netseven.it`), keep GitLab CI.
- **Generated-doc language** → **Italian-first**. `AGENTS.md`, `docs/`, and spec scaffolds are written in Italian; commands, code identifiers, and tool names stay in their native form.
- **`--agents`** → unchanged (posture auto-detection as canonical). No default target agent is forced.

These defaults change only what `fix`/`init` *generate* and which CI template is used. They do not by themselves change scores.

---

## 2. Dimension weight overlay (total = 100)

Net7 raises Security slightly and adds an **Accessibility & Compliance** dimension (PA priority), funded by trimming the other dimensions. Replaces the canonical weights:

| # | Dimension (id) | Base wt | **Net7 wt** |
|---|----------------|--------|-------------|
| 1 | Agent Instructions & Context (`agent_instructions_context`) | 18 | **16** |
| 2 | Navigability & Code Intelligence (`navigability_code_intelligence`) | 18 | **16** |
| 3 | Testing & Feedback (`testing_feedback`) | 16 | **15** |
| 4 | CI/CD, Automation & Governance (`cicd_automation_governance`) | 14 | **13** |
| 5 | Agent Tooling & Capabilities (`agent_tooling_capabilities`) | 12 | **11** |
| 6 | Security & Sandbox (`security_sandbox`) | 12 | **13** |
| 7 | Spec-Driven Workflow & Docs (`spec_driven_workflow_docs`) | 10 | **8** |
| 8 | **Accessibility & Compliance** (`accessibility_compliance`) | — | **8** |

**Weight check**: 16+16+15+13+11+13+8+8 = **100**. ✅ (Weights are tunable; keep the total at 100.)

The 8th dimension is appended after the canonical seven. `report`/`diff` iterate the `dimensions` keys dynamically, so it renders and diffs like any other dimension.

---

## 3. Added dimension — Accessibility & Compliance (`accessibility_compliance`, weight 8)

Sub-criteria (sub-weights sum to 100; all `portable` — these are agent-agnostic project signals):

| id | Wt | Layer | Check |
|----|----|-------|-------|
| `wcag_signals` | 40 | portable | Accessibility tooling/tests present: `axe-core`/`jest-axe`/`cypress-axe`/`@axe-core/*`, `pa11y`/`pa11y-ci`, `lighthouse`/`@lhci/cli`, `eslint-plugin-jsx-a11y`; a11y tests; an "Accessibilità"/"Accessibility" section in `AGENTS.md`/`README`; WCAG/AgID reference. For WP/Bedrock+Sage: documented theme a11y conventions. |
| `a11y_in_ci` | 30 | portable | An accessibility check wired into CI or pre-commit: a `pa11y-ci`/`lhci autorun`/axe step in `.gitlab-ci.yml` or `.github/workflows/*`, or an a11y hook in `.pre-commit-config.yaml`/`.husky/`/`.lefthook.yml`. |
| `compliance_docs` | 30 | portable | Committed PA/compliance docs: an accessibility statement (**dichiarazione di accessibilità** / AgID), a GDPR/privacy note, a cookie policy, or a compliance section under `docs/`. Reward a real statement over a placeholder. |

**Sub-weight check**: 40+30+30 = **100**. ✅

Scoring uses the canonical 0/25/50/75/100 rubric and the standard score math from `scoring.md` (this dimension's `raw_score` × 8 / 100 = its `weighted_score`).

### Remediation entries (this dimension)

#### `wcag_signals`
- **why**: Net7 PA/cultural projects are bound by Italian accessibility law (Legge Stanca / AgID guidelines, WCAG 2.1 AA). Committed a11y tooling and tests give an agent a verifiable accessibility oracle and encode the requirement where it is enforced.
- **consequence**: Without a11y signals, agents emit inaccessible markup (missing labels, poor contrast, non-semantic structure) that fails audits late, forcing expensive rework and risking non-compliance penalties for PA clients.
- **fixable_by**: `partial`
- **fix_ref**: `/agent-ready fix accessibility_compliance` adds an a11y testing tool config for the stack (e.g. `pa11y-ci`/`@lhci/cli` for web, `jest-axe`/`eslint-plugin-jsx-a11y` for React) and an "Accessibilità" section in `AGENTS.md`; writing real a11y tests and fixing violations is human work.
- **effort**: Med

#### `a11y_in_ci`
- **why**: An automated accessibility gate in CI/pre-commit makes the WCAG requirement mandatory rather than aspirational — the highest-leverage way to keep agent-authored UI changes compliant on every change.
- **consequence**: Without an a11y gate, regressions accumulate silently between manual audits; PA acceptance (collaudo) then surfaces a backlog of violations at the worst time.
- **fixable_by**: `skill`
- **fix_ref**: `/agent-ready fix accessibility_compliance` — adds a `pa11y-ci`/`lhci autorun` (or axe) job to the project's CI (GitLab CI by default; GitHub Actions when detected) wired to the dev URL/build output.
- **effort**: Low

#### `compliance_docs`
- **why**: PA projects must publish an accessibility statement (dichiarazione di accessibilità) and handle GDPR/privacy and cookies. Committed compliance docs give agents and contributors the authoritative, project-specific obligations instead of guessing.
- **consequence**: Missing compliance docs mean obligations live only in someone's head; agents omit required notices, and the client is exposed to legal/contractual risk discovered only at audit.
- **fixable_by**: `partial`
- **fix_ref**: `/agent-ready fix accessibility_compliance` scaffolds `docs/accessibilita.md` (accessibility-statement stub, AgID-aligned) and a privacy/GDPR note stub in Italian; filling in the real declared conformance, contacts, and data-processing specifics is human work.
- **effort**: Med

---

## 4. Sub-criteria adjustments to the base rubric

### OpenSpec recognition (Dim 7 — Spec-Driven Workflow & Docs)

Net7 uses **OpenSpec** as its spec-driven framework. Extend the evidence patterns of the existing sub-criteria (do **not** change their weights or layer):

- `spec_tasks_dir` — additionally treat an `openspec/` directory as a strong positive signal: `openspec/config.yaml` (or `.yml`), `openspec/specs/`, and `openspec/changes/<change>/{proposal.md,design.md,tasks.md}`. A populated `openspec/` satisfies this sub-criterion at least as well as a generic `specs/` directory; absence of `specs/` is **not** a gap when `openspec/` is present.
- `acceptance_criteria` — count acceptance criteria / "Definition of Done" found in OpenSpec `proposal.md`/`tasks.md` (and `spec.md` deltas) toward this sub-criterion.

This prevents a false negative for Net7 repos that use `openspec/` instead of `specs/`.

---

## 5. Generated-file template overrides (`fix` / `init`)

When the `net7` profile is active, the generators in `agent-ready-fix` / `agent-ready-init` use these overrides instead of (or in addition to) the canonical templates. All other generator behavior — the confirmation gate, "never overwrite", append-where-sensible, detected-not-invented content — is unchanged.

### CI — GitLab CI by default
- Emit **`.gitlab-ci.yml`** (not `.github/workflows/ci.yml`) running the detected **test** and **lint** commands, unless detection says GitHub (see §1). Skeleton:
  ```yaml
  stages: [lint, test]
  # Self-hosted runner on gitlab.netseven.it: set an appropriate `tags:` value.
  lint:
    stage: lint
    script:
      - <detected lint command, e.g. composer run lint / npm run lint / ruff check .>
  test:
    stage: test
    script:
      - <detected test command, e.g. composer test / npm test / pytest>
  ```
  Fill commands from detection (`composer.json` scripts for PHP, `package.json`, `pyproject.toml`, Makefile, …). Use TODO-by-stack placeholders only when nothing is detected (greenfield), clearly marked — never invented commands.
- For the **`a11y_in_ci`** sub-criterion, add a `pa11y-ci` / `lhci autorun` (or axe) job to the same pipeline.

### `AGENTS.md` — Italian-first scaffold
- Generate `AGENTS.md` (canonical, **< 200 lines**) with Italian section headings, e.g.: `## Panoramica`, `## Comandi (build · test · lint)`, `## Struttura`, `## Convenzioni`, `## Esecuzione sicura`, and **`## Accessibilità & Conformità`** (note the WCAG/AgID obligation + where a11y is checked). Commands, paths, and tool names stay native. Bridges to `claude` via symlink as canonical.

### Spec dimension — OpenSpec, not generic `specs/`
- If **`openspec/` exists**, recognize it and do **not** generate a competing `specs/` directory or `specs/TEMPLATE.md`.
- If absent, scaffold an **OpenSpec-style** baseline instead of `specs/TEMPLATE.md`: an `openspec/` structure with a change template (`proposal.md` + `tasks.md` carrying an acceptance-criteria section), in Italian.

### Accessibility & Compliance generators (new dimension)
- `a11y_in_ci` (skill): add the a11y CI/pre-commit job (above).
- `wcag_signals` (partial): add an a11y testing-tool config for the stack and an "Accessibilità" section in `AGENTS.md`.
- `compliance_docs` (partial): scaffold `docs/accessibilita.md` (accessibility-statement stub, AgID-aligned) and a privacy/GDPR note stub — Italian, placeholders clearly marked.

### Pre-commit
- Keep the canonical pre-commit baseline; when generating for the accessibility dimension, note (or add) an a11y/lint hook where the stack supports it.

---

## 6. Notes for the scan

- Use generic stack detection (PHP/Composer included) to fill commands and structure — the profile relies on the base scan's detection, it does not add stack-specific adapters.
- Record `"profile": "net7"` in `agent-ready-scores.json`, and emit all eight dimensions (canonical seven + `accessibility_compliance`) with the post-overlay weights from §2.
- The terminal summary and report bars include the 8th dimension; the ASCII-bar format (16 chars wide) is unchanged.
