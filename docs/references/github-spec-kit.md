# GitHub Spec Kit - reference

- **Source:** https://github.com/github/spec-kit
- **Version / commit:** `main` branch as read on 2026-12-16
- **Retrieved:** 2026-12-16
- **License:** MIT
- **Upstream description:** "Toolkit to help you get started with SDD or any other process!"
- **Docs site:** https://github.github.io/spec-kit/

Spec Kit is GitHub's open-source toolkit for **Spec-Driven Development (SDD)**: the specification
is written first, then carried through planning, task breakdown and implementation, so the coding
agent works from an artefact instead of from a prompt.

Kept here because this site is built with AI assistance and its copy is its product. A written
spec is the cheapest way to stop a page from drifting away from what it promises.

This file was written from the upstream README. The CLI was **not** run in this repository, so the
install commands are the upstream ones, not verified locally.

---

## The process it implements

| What you need | Process | Outcome |
|---|---|---|
| Build a feature or page | Spec-Driven Development | A spec carried through planning, implementation and convergence |
| Diagnose and repair broken behaviour | Bug fixing | Assessed cause, scoped fix, recorded verification |
| Decide whether an idea deserves investment | Idea assessment | An evidence-backed go, clarify or stop decision |
| Adopt or create a different process | Your own process | A process assembled from reusable primitives |

SDD ships in the core install. Bug fixing and idea assessment are bundled **extensions** you add
when needed. They are independent entry points, not mandatory phases.

## The SDD loop

Run these as skills in the coding agent's chat, one at a time, reviewing each result before
continuing. The syntax below is GitHub Copilot's; each supported agent has its own invocation
form.

```text
/speckit-constitution   Set the project's principles: quality, testing, maintainability.
/speckit-specify        State what to build and why, in the agent's chat.
/speckit-plan           Choose the technical approach and constraints.
/speckit-tasks          Break the plan into ordered, checkable tasks.
/speckit-implement      Build.
/speckit-converge       Compare what was built against the spec; repeat until it reports converged.
```

`constitution` is written once per project. The rest repeat per feature. `implement` and
`converge` alternate until convergence passes.

## Install (upstream instructions)

Requires Python 3.11+, `uv`, and a supported AI coding agent on Linux, macOS or Windows
(PowerShell 7+ on Windows).

```bash
uv tool install specify-cli
specify init my-project --integration copilot
cd my-project
```

This repository already exists, so the relevant path is upstream's "existing projects" guide
rather than a fresh `init`. Integration keys for other agents are in the integrations docs.

## Where it would pay off on this site

| Task | Worth a spec? | Why |
|---|---|---|
| A new page (e.g. a service line, a concept demo write-up) | Yes | Structure, Kannada parity, pricing consistency and the honesty rules all have to hold at once |
| A pricing or tier change | Yes | Touches `pricing.html`, `services.html`, the README and possibly `sitemap.xml`; a spec keeps them in step |
| Adding Kannada copy to a page | Maybe | Worth it when legal or FAQ wording is involved, where a mistranslation is a claim |
| A CSS or Tailwind fix | No | The loop costs more than the change |
| A typo or a broken link | No | Just fix it |

The rule this repository already lives by - no invented results, no claiming undelivered
features - is exactly the kind of constraint a `constitution` file is for. Write it once, and the
agent stops needing to be reminded.

## Composable primitives

| Capability | Mechanism |
|---|---|
| Switch between coding agents | Integration |
| Add a command, quality gate or whole process | Extension |
| Connect the process to an external tool or service | Extension |
| Run commands before or after Spec Kit commands | Extension hook |
| Adapt templates, terminology or methodology | Preset |
| Enforce organisational or regulatory standards | Preset |
| Override a template for one project | Project-local override |
| Automate prompts, gates and shell tasks | Workflow |
| Modify an installed workflow without forking it | Workflow overlay |
| Install a curated setup for a role or team | Bundle |
| Discover or host community components | Catalog |
| Work offline or behind a firewall | Local sources and self-hosted catalogs |

Catalogs can be searched from the CLI, for example `specify extension search` or
`specify bundle search`. The upstream README is explicit that catalog listings are **not audits or
endorsements**: review community source before installing it.

## Relationship to the Project Wednesday scaffold

The scaffold in `kartik-h6/Knowledge_OS` under `scaffolds/project-wednesday/` holds the standing
constraints - `AGENTS.md`, `MEMORY.md`, `DECISIONS.md`, `WORKFLOWS.md`, the five roles and the
gates. Spec Kit supplies the per-feature artefact that those files expect:

| Scaffold file | Spec Kit equivalent |
|---|---|
| `AGENTS.md` | `constitution` |
| `ROLES.md` - Design | `specify` |
| `DECISIONS.md` | `plan` |
| `ROLES.md` - Development | `tasks` + `implement` + `converge` |
| `STANDARDS_AND_GATES.md` | unchanged - Spec Kit does not replace lint, tests or the security gate |

For this site, a spec that names the pages it touches, the Kannada parity requirement, and the
honesty rule ("planned features are not claims") is worth more than any prompt.

## Unverified

- The install commands and skill names above come from the upstream README as read on 2026-12-16
  and were not executed here.
- The toolkit's command surface has changed between releases. Pin a version and re-read the docs
  on upgrade instead of trusting memory.
