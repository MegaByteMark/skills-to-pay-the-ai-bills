# Skills to Pay the AI Bills

A library of 10 self-contained **persona skills** — single-file `SKILL.md` definitions an AI coding agent loads on demand to take on a role: business analyst, architect, engineer, QA, and more. Each persona is a short numbered-rules file — self-explanatory, no dependencies, no plumbing skills.

Compatible with **opencode**, **Claude**, and any `.agents`-compatible runtime.

---

## Which persona do I load?

| Scenario | Load |
| :-- | :-- |
| Discover requirements; write or amend a PRD & FDS (greenfield or inherited system) | `ba` |
| System blueprint, data model, ADRs, coding standards, codebase docs, domain glossary | `architect` |
| UI/UX prototypes, versioned design system, accessibility audit & gate | `designer` |
| Turn requirements into a backlog: epics, stories, milestones, execution-order roadmap | `po` |
| Implement a feature, debug, refactor, review, raise a PR | `swe` |
| Audit a change — coverage, security/governance, mutation adequacy, regression sweep | `qa` |
| Independent one-shot audits: security & governance, test coverage, blueprint drift | `auditor` |
| Cut a release, ship a hotfix, scaffold CI/CD, generate release notes | `devops` |
| Learn a language or technology — tutoring with spaced repetition and mastery tracking | `teacher` |
| Business model canvas, value proposition, competitor analysis, go-to-market | `business-consultant` |

Just ask — the agent sees each installed persona's name + description and loads the right one. Slash commands live in each persona's frontmatter description (e.g. `/qa release-gate`, `/devops release 1.4.0`).

---

## Install

Each persona is a folder containing a `SKILL.md`. Copy or symlink the folders you want into one of the locations the agent searches:

| Scope | opencode | Claude | agents |
| :-- | :-- | :-- | :-- |
| Project | `.opencode/skills/<name>/` | `.claude/skills/<name>/` | `.agents/skills/<name>/` |
| Global | `~/.config/opencode/skills/<name>/` | `~/.claude/skills/<name>/` | `~/.agents/skills/<name>/` |

```sh
# Install everything globally for any agent
cp -R skills/* ~/.agents/skills/

# …or symlink a single persona (handy while iterating)
ln -s "$PWD/skills/swe" ~/.config/opencode/skills/swe
```

Rules that matter for discovery:

- Keep each folder name exactly as-is — it must equal the `name` in its frontmatter and match `^[a-z0-9]+(-[a-z0-9]+)*$`.
- Discovery is **flat** (`skills/*/SKILL.md`); do **not** nest folders or they won't be found.
- `SKILL.md` must be upper-case, and `name` must be unique across every install location.

---

## The persona chain at a glance

The delivery personas form an end-to-end pipeline; the rest are specialists you pull in as needed.

```mermaid
flowchart TD
    BC[business-consultant — strategy] -.-> BA[ba — requirements]
    BA --> ARCH[architect — system design]
    ARCH --> DES[designer — UI/UX]
    ARCH --> PO[po — backlog & roadmap]
    DES --> PO
    PO --> SWE[swe — build & review]
    SWE --> QA[qa — audit & verify]
    QA --> DO[devops — release & CI/CD]
    AUD[auditor — independent audits] -.-> QA
    T[teacher — learning] -.-> SWE
```

Personas hand off through artefacts in your repo (`docs/requirements/`, `docs/architecture/`, `docs/design/`, tracker work items) — never by spawning each other. When a persona needs work outside its role, it tells you which persona to load next.

---

## Authoring personas

A persona is one short, self-explanatory file — no embedded contracts, no external references:

- **Frontmatter:** `name` (must equal the folder name), a command-leading `description` (≤1024 chars), `license: MIT`, and `metadata.version`.
- **Body:** `# <NAME> Execution Rules` — numbered rules, one per guardrail, dense enough that the whole file stays around 500 tokens. A rule that needs a concept defines it inline.
- **No Mermaid inside `SKILL.md`** — Mermaid is welcome in generated artefacts.

Changing a persona:

- Bump `metadata.version` — major for breaking changes, minor for features, patch for fixes.
- Land persona changes only after an **A/B verification gate**: run the same task twice with subagents — the old persona (from git history) vs the new — on identical scratch repos, and document the differences in the PR. The gate has caught real regressions (a lost TDD gate, checkpoint rationalization, vocabulary drift) and confirmed guardrails hold.
- Branch `feature/<slug>` off `develop`; open PRs into `develop` and reference the issue.

## License

MIT
