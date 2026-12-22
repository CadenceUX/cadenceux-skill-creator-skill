---
name: cadenceux-skill-creator
description: >-
  Creates, updates and reviews Claude skills for CadenceUX, Claris FileMaker projects and a
  developer's own skills, to Anthropic's skill authoring best practices. Covers the full loop: capture intent, write evals
  first, draft SKILL.md with progressive disclosure, test on Haiku, Sonnet and Opus against a
  no-skill baseline, iterate, then package for GitHub, the cadenceux plugin marketplace and
  Claude.ai. Includes staleness checks for skills that catalog a vendor's plugin, API or product.
  Use when building a new skill, updating or auditing an existing one, writing skill evals,
  fixing a skill that isn't triggering, or publishing a skill release, even when phrased
  casually ("make a skill for X", "update the Y skill", "my skill isn't triggering"). Not for
  hooks or anything that must be enforced rather than advised; that belongs in a plugin.
license: CC-BY-4.0
compatibility: >-
  Claude Code (recommended for builds, evals and packaging), Claude.ai, Claude Desktop and
  Cowork.
metadata:
  author: Darrin Southern, CadenceUX
  version: "2.4.4"
---

# CadenceUX Skill Creator

Builds and maintains Claude skills to Anthropic's authoring best practices, with CadenceUX's
packaging and publishing conventions on top. The reference example of a finished skill is
`claris-filemaker-pro` v2.1.0 (github.com/CadenceUX/claris-filemaker-pro-skill): match its
frontmatter, structure, evals and packaging.

## Requirements

| Kind | Name | Used for | Surfaces |
|---|---|---|---|
| CLI | `python3` (standard library only) | `scripts/validate_skill.py` | Claude Code; elsewhere, give the developer the command |
| CLI | `git`, `gh` (signed in) | Tags, pushes, GitHub releases, version checks | Claude Code |
| CLI | `claude` | Installing plugins; `claude -p` for measured trigger tests | Claude Code |
| Path | `~/.claude/plugins` | Where Anthropic's `skill-creator` plugin and its `run_loop.py` are installed | Claude Code |
| Path | `~/.config/cadenceux-skill-creator/sensitive-terms.txt` (optional, the developer's own, never in a skill) | Client names, domains and accounts the validator must fail on | Claude Code |
| Environment variable | `CADENCEUX_SENSITIVE_TERMS` (optional) | Points the validator at a different terms file | Claude Code |
| API | `api.github.com`, `raw.githubusercontent.com` (public, no key) | Vendor release checks; this skill's version check | Any surface that can fetch |

Plain Claude.ai chat can write and review skills but can't validate, run evals or package:
say so, and hand over the exact commands.

## Workflow

Copy this checklist into the response and tick it off. Jump in at the step the work is at.

```
Skill progress:
- [ ] 1. Environment check (model and surface)
- [ ] 2. Capture intent
- [ ] 3. Write 3+ evals; run the baseline (no skill, or the released version)
- [ ] 4. Draft the skill: minimum content that passes the evals
- [ ] 5. Validate: run scripts/validate_skill.py, fix, re-run until clean
- [ ] 6. Run the evals on Haiku, Sonnet and Opus; compare with the baseline
- [ ] 7. Iterate until evals pass; tune the description
- [ ] 8. Package and publish
```

## 1. Environment check

Note the **model** and **surface** before any work, and say so in one sentence if the
environment is a poor fit ("this is a catalog audit; worth switching to Opus first"). Don't
block light work waiting for a better environment.

**Read the model from two signals.** The "You are powered by …" system-prompt line is fixed at
session start; a later `/model` output (`Set model to …`) overrides it. Re-read both each time
rather than recalling an earlier turn.

| Task | Model |
|---|---|
| Reference-catalog builds and audits, accuracy reviews, multi-skill consistency passes | The most capable available (Opus or better). A July 2026 audit at that tier found 58 missing steps and 8 phantom entries that had survived earlier passes. |
| Wording, description tuning, README/CHANGELOG, packaging | Sonnet is fine; the validator and checklist are the guardrails. |

If heavy work proceeds on Sonnet anyway, load `cadenceux-sonnet-craft` if it's installed (and
`cadenceux-fable-mode` too when the skill being built touches live FileMaker state). If neither
is installed, apply the core discipline directly: define the victory condition first, evidence
over "should be accurate", cap same-error retries at two, keep diagnosis separate from action,
no unrequested scope.

**Surface.** Build, validate, run evals and package from Claude Code (code execution, subagents,
the real filesystem). Check the rendered skill card and real triggering in Claude.ai after
upload. Details: [references/execution-surfaces.md](references/execution-surfaces.md).

## 2. Capture intent

**First, whose skill is it?** A CadenceUX skill, or the developer's own? Ask once, before
anything is named; the answer decides the author, prefix, licence and release path. For the
developer's own skill, follow [Building a developer's own skill](#building-a-developers-own-skill).

If the conversation already holds the workflow ("turn this into a skill"), extract the answers
from it first: tools used, steps, corrections, input and output formats. Then ask only for the
gaps:

1. What should the skill enable Claude to do, and when should it trigger (phrases, file types,
   contexts)?
2. What does good output look like?
3. Does it need bundled scripts or reference files?
4. Does it catalog something external that changes (a plugin, an API, a product)? Then it needs
   a staleness check from the start: [references/verification-patterns.md](references/verification-patterns.md).
5. Will it be published to GitHub or the marketplace? Then it needs `VERSION`, the
   self-version check and `.claude-plugin/plugin.json` from the start.
6. Does any part need a **guarantee** ("always block X", "never allow Y")? A skill is advice
   and bends under context pressure. Enforcement is a hook packaged in a plugin; route that part
   to `cadenceux-plugin-creator` and say so plainly.
7. What does it **reach and touch**? Every path, MCP connector, API, environment variable, CLI
   and account it needs goes in a `## Requirements` section. Any client, server or account it
   works with stays **out** of the skill: the skill says where to read those values (a local
   config, an environment variable, memory), never the values.

## 3. Evals first

Write the evals before the skill, so it solves observed gaps rather than imagined ones:

1. Run 3+ representative prompts **without** the skill and note what goes wrong.
2. Turn those failures into cases in `evals/evals.json` with `must` and `must_not` facts.
3. Add near-miss prompts that should **not** trigger the skill.
4. Record the baseline score. For a new skill the baseline is no skill. For an update it's the
   **released version**, snapshotted from its tag before any edit: almost anything beats no
   skill, so only the release shows whether the change helped.

Format, grading and running across models: [references/testing-and-evals.md](references/testing-and-evals.md).

## 4. Draft the skill

### Frontmatter (CadenceUX standard; a developer's own skill uses their author and licence)

```yaml
---
name: kebab-case-name
description: >-
  Third person. What it does, then "Use when …" with concrete triggers and key terms,
  then "Not for …" for the nearest out-of-scope neighbours.
license: CC-BY-4.0
compatibility: >-
  The surfaces it's designed and tested for, plus any hard requirement.
metadata:
  author: Darrin Southern, CadenceUX
  version: "1.0.0"
---
```

Hard limits (checked by `scripts/validate_skill.py`): `name` ≤ 64 characters, lowercase letters,
numbers and hyphens only, no "anthropic" or "claude"; `description` non-empty, ≤ 1,024
characters, no XML tags; `compatibility` ≤ 500 characters; only the keys `name`, `description`,
`license`, `allowed-tools`, `compatibility`, `metadata`. Rationale, card rendering and
versioning rules: [references/frontmatter.md](references/frontmatter.md).

Those six keys are the portable set. A skill that ships **only** in a Claude Code plugin can
also use Claude Code's own fields (`when_to_use`, `disable-model-invocation`, `argument-hint`,
`context: fork`, `paths`), `$ARGUMENTS` and `${CLAUDE_SKILL_DIR}`. One such key makes it
Claude Code–only: no `.skill` or zip upload. Fields and rules are in the same reference.

### Sensitive data and requirements

Everything in the folder travels: every upload, every `.skill` file, every commit, the evals
too. So no secrets, no client names, server URLs, IP addresses or accounts on any server, no
account or property IDs (the developer's own included), and no `/Users/<name>/` paths, in any
file. Examples and evals use reserved placeholders (`fms1.client.example`, `192.0.2.10`,
`name@example.com`). Client names and account names have no shape a scan can spot: keep them
in the developer's private terms list, which the validator fails on. Everything the skill reaches goes in `## Requirements` (kind, name, what
for, which surfaces). The validator fails on secrets, warns on the rest, and checks the
inventory against Requirements. Rules, placeholders and the table format:
[references/sensitive-data-and-requirements.md](references/sensitive-data-and-requirements.md).

### Description

The description is all Claude sees when choosing among 100+ skills. Write it in the **third
person** ("Creates …", never "I can …" or "You can …"), say **what** and **when**, include the
terms users actually type, and close with a "Not for" clause naming the nearest neighbours.
Leave out counts and versions; they go stale and the description can't warn anyone.

### Structure and progressive disclosure

```
skill-name/
├── SKILL.md              overview and navigation; body under 500 lines
├── VERSION               bare version string, same as metadata.version
├── CHANGELOG.md
├── README.md
├── references/           loaded on demand, one level deep from SKILL.md
├── scripts/              run by Claude as part of the skill
├── maintainer/           build and verification tools; not part of the skill's job
├── evals/evals.json      plus dated results files
└── .claude-plugin/plugin.json
```

- Keep the SKILL.md body under 500 lines. Split by domain or task into `references/` and link
  each file **directly from SKILL.md**; never chain references (a link inside a reference file
  may only be partially read).
- Any reference file over 100 lines starts with a `## Contents` list.
- Name files for their content (`error-codes.md`, not `doc2.md`); forward slashes in every path.
- Large catalogs: consolidate into a few JSON files, never one file per category. Uploads fail
  above roughly 200 files.

### Writing the body

- **Concise.** Claude is already capable; add only what it doesn't know. Cut every sentence
  that doesn't change behaviour.
- **Explain the why.** A reason lets Claude handle the case the rule didn't foresee; a bare
  ALWAYS or NEVER in capitals doesn't. Reserve hard rules for fragile steps, and give them
  their reason too.
- **Degrees of freedom match fragility.** Open tasks get guidance and heuristics; fragile
  sequences get exact commands ("run exactly this; add no flags").
- **One default, with an escape hatch**, not a menu of equal options.
- **Workflows** for multi-step tasks, with a copyable checklist; **feedback loops** for quality
  (validate → fix → repeat; proceed only when clean).
- **Concrete examples**: input/output pairs where style matters.
- **Consistent terminology**: one term per concept, used throughout.
- **No time-sensitive instructions** ("before August, use …"). Put superseded methods in an
  "Old patterns" section.
- **MCP tools by fully qualified name** (`ServerName:tool_name`).
- **Cite other skills by dated events and durable facts, never live state.** "Its July rebuild
  hit 241 files" stays true; "covers 7,370 functions" goes stale. Point at the other skill's
  own `VERSION`, catalog meta block or CHANGELOG for current numbers.
- **Name dependencies exactly** (`claris-filemaker-pro`, not "a FileMaker reference skill"),
  and name known look-alikes as non-sources. Generic phrasing gets substituted when a similar
  toolset shares the session.
- **Never name an unreleased or private-beta product** in a skill headed for a public repo;
  describe it generically until it ships.
- **No surprises**: nothing in the skill that someone reading only the description wouldn't
  expect.
- **Declare deliberate overlaps** between skills in a "Relationship to other skills" section in
  both, naming the maintained home of the shared rules and a maintenance trigger.

### Scripts

- Scripts handle their own errors with specific messages; they don't hand failures back to
  Claude to improvise.
- Explain every constant (why 30 seconds, why 3 retries).
- List required packages and how to install them; never assume they're present.
- Say whether Claude should **run** a script or **read** it as reference.
- Tools the maintainer runs to build or verify the skill live in `maintainer/`, not `scripts/`.
- Wording depends on where the skill runs (plain chat can't execute anything):
  [references/execution-surfaces.md](references/execution-surfaces.md).

## 5. Validate

Run the validator from this skill's folder against the skill being built:

```bash
python3 scripts/validate_skill.py /path/to/skill-folder
```

It checks the frontmatter limits, body length, reference depth and contents lists, VERSION and
plugin.json agreement, and file count, and prints each failure with the fix. It also scans
every file for secrets (fail) and client, account or personal data (warn), and lists every
path, connector, API, variable and CLI the skill mentions against its `## Requirements`. Add
`--claude-code` for a Claude Code–only skill. Fix, re-run, and continue only when it reports
clean; treat every sensitive-data warning as a fix unless the value is a public fact or a
reviewed fictional test value (then list it in `sensitive-allow.txt`). Then work through the judgement items in
[references/validation-checklist.md](references/validation-checklist.md).

## 6–7. Test and iterate

In Claude Code, launch every run in one turn: each case on Haiku, Sonnet and Opus plus the
baseline, a fresh subagent per run.

- **Record tokens and time** from each run's completion notice as it arrives; nothing else
  keeps them. A skill that passes at twice the tokens isn't earning its context either.
- **Grade by script** whatever a script can check, and flag cases the baseline also passes:
  they test nothing.
- **Read the transcripts**, not only the answers. If several runs each wrote the same helper,
  bundle one tested script in `scripts/`.
- Generalise each failure into a fix to the skill, not a patch for that one prompt, and re-run.

**Description: measure, don't guess.** Build about 20 realistic should-trigger and near-miss
queries, then run Anthropic's `run_loop.py`. It runs each one through `claude -p` several
times and picks the best description on a held-back set. Before blaming the wording, check
Claude Code is showing the description at all: it cuts at 1,536 characters and drops
descriptions of the least-used skills when too many are installed.

Save results as `evals/results-YYYY-MM-DD.md`. In Claude.ai chat there are no subagents or
`claude -p`: run the cases yourself, skip the baseline, and call trigger checks unmeasured.
Full procedure and commands: [references/testing-and-evals.md](references/testing-and-evals.md).

## 8. Package and publish

**A developer's own skill:** hand over to `cadenceux-github`, which publishes from their own
GitHub account (account setup, client-material scrub, repo, release archives, install check).
The rest of this section is CadenceUX's release path.

GitHub repo, `VERSION`, tagged release, `plugin.json`, the `cadenceux` marketplace entry,
release `.zip` and `.skill` archives, and the rule for amending an unshipped version:
[references/packaging-and-release.md](references/packaging-and-release.md).

Build the release archives from the tag with `cadenceux-github`'s `build_release.sh`, never
from a working folder, and run
`python3 scripts/validate_skill.py --archive <file>.zip` on each before attaching it: it fails
an archive missing `VERSION`, `CHANGELOG.md` or `README.md`, or carrying `.claude-plugin/`
(leave the manifest out and say why: the Claude app's skill upload rejects an archive with a
plugin manifest; the marketplace reads it from the repo).

Releases are export-only from here. This skill can produce the files and push to GitHub; it
can't install anything into Claude.ai. Say so rather than reporting a skill as "installed".

## Staleness checks and catalog accuracy

Skills that snapshot an external product need a drift signal that's been proven to move, a
documentation-freshness note, and counts re-derived from the vendor's source every release.
Read [references/verification-patterns.md](references/verification-patterns.md) before working
on any catalog or vendor skill.

## This skill's own version check

On the first skill-building request of a session, once:

1. Fetch `https://github.com/CadenceUX/cadenceux-skill-creator-skill/raw/main/VERSION`.
2. If it's newer than `metadata.version` above, open the first response with:
   > ⚠️ **Skill update available.** This is v[installed]; v[latest] is at
   > https://github.com/CadenceUX/cadenceux-skill-creator-skill/releases
3. If the fetch fails, skip silently. Don't repeat the notice in the same session.

## Building a developer's own skill

Everything in steps 1–7 applies unchanged: evals first, a no-skill baseline, the validator,
three models. What changes is whose name is on it.

- **Collect their details once:** author name and URL, a name prefix if they want one (none is
  fine), and a licence (CC BY 4.0 for a mostly-prose skill, MIT for mostly scripts). Use them in
  `metadata.author`, the README, `LICENSE` and `plugin.json`, and set `license:` to match.
- **Leave out every CadenceUX convention below:** the `cadenceux-` and `claris-` prefixes, the
  CadenceUX attribution line, the `cadenceux` marketplace, `versions.json` and the release
  folder. Write in the developer's own English.
- **Keep:** the preview rule (never publish preview version numbers), and a self-version check
  pointing at their own repo's `raw/main/VERSION` once the repo exists.
- **Validate with `--own`:** `python3 scripts/validate_skill.py --own /path/to/skill` drops the
  CadenceUX-only warnings and warns if CadenceUX branding has leaked in.
- **Publish** with `cadenceux-github` (step 8). An update starts here (content, evals) and
  ships there.

## CadenceUX conventions (CadenceUX skills only)

- `cadenceux-` prefix for brand and workflow skills; `claris-` for FileMaker reference skills.
- Australian English in everything user-facing. "CadenceUX" is one word.
- The SKILL.md `## Licence` section and the README both end with:
  `Built and maintained by [Darrin Southern](https://www.linkedin.com/in/darrin-southern/) from [CadenceUX](https://cadenceux.com.au).`
- README install section: the `cadenceux` marketplace first, then the double-click `.skill`
  file (macOS), then the Customize → Skills zip upload, both linked as
  `releases/latest/download/<name>.skill|zip`, with a note not to use GitHub's source zips.
- FileMaker skills assume the Claris FileMaker Agentic Development Kit (ADK) may be installed: where
  ADK can read or change the file directly, defer to it rather than generating clipboard XML
  or copy-paste snippets.
- Every published skill carries a skill update self-check (the repo's `raw/main/VERSION`, once
  per session) that defers to `fmp-dev-orchestrator`'s stack check when that's installed.
- Preview programs: never publish preview version numbers (builds from a Claris preview
  program, such as the ADT preview before ADK shipped, or preview FileMaker Pro builds) in skill
  files, changelogs, evals or release notes. Report them to the user from their own install only.
  Public releases (ADK, FileMaker 26.1) are published normally. The validator fails on an ADT
  preview version number.
- On every FileMaker skill release, update `versions.json` in `CadenceUX/cadenceux-skills`
  (the skill's new version; `tested_with` for public products only).

## Relationship to other skills

- **claris-filemaker-pro** — the reference implementation of these practices.
- **cadenceux-sonnet-craft** / **cadenceux-fable-mode** — how rigorously a session works; this
  skill owns what a good skill looks like. It defers to them and keeps no copy of their rules.
- **cadenceux-github** — publishes a developer's own skill from their GitHub account and
  reviews their published skills for unreleased changes. This skill builds and tests, then
  hands over; an update's content and evals start here and ship there; a review's content
  questions come back here. Both build release archives with its `build_release.sh` (one
  builder, so the two can't drift): when the Claude app's upload rules change, update that
  script and both skills' wording. Its client-material
  scrub and this skill's sensitive-data rules cover the same ground: the maintained home is
  `references/sensitive-data-and-requirements.md` here, plus the validator's scan; its
  "Fixing a committed secret" procedure stays there. Changing either triggers a check of the
  other.
- **cadenceux-plugin-creator** — owns the plugin container: hooks, install verbs, marketplace
  mechanics. It defers here for any SKILL.md a plugin bundles; this skill routes enforcement
  asks there.
- **Anthropic's `skill-creator`** (`skill-creator@claude-plugins-official`) — supplies the
  measured tools: `run_loop.py` for trigger testing, the benchmark aggregator and the review
  viewer. This skill uses them where they are and keeps no copy. It owns CadenceUX conventions,
  `validate_skill.py`, the `evals.json` format and packaging. Its own guidance is the general
  default; where the two differ, this skill wins for CadenceUX and developer skills. When
  Anthropic changes those scripts' options, update testing-and-evals.md.

## Licence

This skill is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Built and maintained by [Darrin Southern](https://www.linkedin.com/in/darrin-southern/) from [CadenceUX](https://cadenceux.com.au).
