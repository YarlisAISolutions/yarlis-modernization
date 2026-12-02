# yarlis-modernization

Legacy to modern (L2M): three Claude Code skills that turn mainframe COBOL/CICS/JCL/DB2 code into traceable BRD/FRD/SRD
requirements and a React + Spring Boot migration design, and the `l2m` CLI that packages them as the npm package
`@l2m/cli` (Apache-2.0). This file is for working on this repo.

## What this repo is

The skills live in `.claude/skills/`. Each is a `SKILL.md`, stdlib-only Python scripts, and references:
- `legacy-code-analysis`: `scripts/inventory.py` (`scan`, `slice`, `domains`, `schema-diff`) builds `docs/analysis/`.
- `requirements-docs`: `scripts/docver.py` (`init`, `new-feature`, `bump`, `validate`, `linkify`, `trace`, `rtm`, `status`,
  `diff`, `index`, `check`, `bumpcheck`, `convert`); `assets/templates/` hold the standard BRD/FRD/SRD/RTM/GAP/CONTEXT
  structures, and `validate` reads the section list from them. `scripts/convert.py` turns `.docx` and `.pdf` inputs into
  `<name>.docx.md` / `<name>.pdf.md` (PDF needs `pdftotext` on the PATH).
- `mainframe-modernization`: `scripts/mapgen.py` drafts the legacy → React/Spring Boot/DB2 mapping from `inventory.json`.

`prompts/` holds the standard prompt structure and per-step templates. `docs/images/` holds the hand-written SVG logo and cartoons.

`AGENTS.md` at the root is not this repo's agent file: it is product content. It ships in the npm package, and `l2m init` writes it into
adopting repos when a non-Claude agent is selected (as a marked section if the file exists; also as `GEMINI.md` for Gemini),
together with the `.github/` kit (`copilot-instructions.md`, `instructions/`, `prompts/`, `agents/`, `ISSUE_TEMPLATE/`, the
PR template and two workflows). Write it for
those repos, and keep it consistent with the skills.

## The l2m CLI (`bin/l2m.js`, `lib/`)

- Node 22+, ESM, **no dependencies or devDependencies** (tests use `node:test`). Keep it that way: nothing for the dep-refresh routine.
- Commands: `init`, `analyze`, `map`, `docs`, `generate`, `prompt`, `doctor`, `version` (`lib/cli.js`). It is a launcher:
  `analyze`/`map`/`docs` pass arguments straight to the bundled scripts, always from the package's own copy
  (`lib/python.js`), never from a target repo's `.claude/skills`. Put new analysis or document logic in the Python scripts, not in JS.
- `lib/config.js` reads `l2m.config.json` (schema `l2m.config.schema.json`); `lib/inputs.js` writes the inputs manifest and
  decides when the source needs a new scan; `lib/doctor.js` checks a machine and repo for `l2m doctor`.
- `generate` keeps the Role, Deliverables, Rules and Verification blocks of `prompts/0N-*.md` word for word and fills the rest
  (`lib/prompts.js`). Changing a prompt's `## N.` headings or adding a `[PLACEHOLDER]` there needs a matching change in `lib/prompts.js`.
- Agent command templates live in `lib/agents.js`. Check a flag against the agent's `--help` before changing it.
- `lib/install.js` is the installer (`l2m init`); `scripts/install.sh` calls it when Node 22+ is present and keeps a bash
  fallback (`L2M_BASH=1` forces it). Change both:
  `bash scripts/check-install-parity.sh` (run in CI) fails when they install different files.
- npm leaves dotfolders out by default: `files` in `package.json` lists `.claude/skills` and the `.github` kit explicitly.
  `bash scripts/check-pack.sh` checks the package contents.
- The 1.0 contract (commands, steps, flags, config keys, exit codes; stable or experimental) is `test/cli-contract.json`, explained in
  `docs/cli.md`. `test/contract.test.js` fails when a stable item disappears or a new one isn't classified, and snapshots `l2m --help`
  and the config schema in `test/snapshots/`. After a deliberate change: update both files, `L2M_UPDATE_SNAPSHOTS=1 npm test`, and
  add a line under "Contract changes" in `docs/cli.md`.
- Run `npm test` (CLI) and `bash tests/selftest.sh` (scripts) after any change. Before a PR, also run what CI runs:
  `bash scripts/check-pack.sh` and `bash scripts/check-install-parity.sh`.
- Release: bump `version` in `package.json` and `.claude-plugin/marketplace.json` together (a test checks this). Merging a
  `package.json` change to `main` runs `.github/workflows/release.yml`, which publishes when npm doesn't have that version yet
  (NPM_TOKEN from Yarlis Keep, or trusted publishing).

## Working on the skills

- Changing a template's `## N. Title` headings changes what `validate` enforces. Update `REQUIRED_DIAGRAMS` in
  `docver.py`, `references/diagrams.md` and `references/writing-guide.md` to the same section numbers.
- Keep the scripts dependency-free (Python 3.9+ standard library).
- Run `bash tests/selftest.sh` after any script change (CI runs it on Python 3.9 and 3.12, plus `npm test`). Add an assertion for every bug fixed.
- Test against AWS CardDemo (clone https://github.com/aws-samples/aws-mainframe-modernization-carddemo outside this repo):
  `inventory.py scan --src <carddemo>/app --out /tmp/an` should report 0 unresolved references; then exercise
  `docver.py init/bump/linkify/trace/validate/rtm` on a scratch `docs/requirements`.
- Documents cite evidence as `path:line` turned into links by `docver.py linkify`. Never paste legacy source into templates or examples.
- `docs/demo/` is the public CardDemo walkthrough (sign-on CC00 + add user CU01, CardDemo pinned in `scripts/check-demo.sh`).
  The `demo` job in `selftest.yml` runs `bash scripts/check-demo.sh`, which fails when a template, `docver.py` or `mapgen.py`
  change alters the committed output. After a deliberate change: `L2M_UPDATE_DEMO=1 bash scripts/check-demo.sh` and review the diff.
  `test/demo.test.js` checks the output without CardDemo. Never commit CardDemo source.
- `skill-evals/` is local eval output and is git-ignored.

## CI and git

- `.github/workflows/selftest.yml` (jobs `selftest` on Python 3.9 and 3.12, and `demo`) runs only when skills, `tests/`,
  `test/`, `scripts/`, `bin/`, `lib/`, `prompts/`, `package.json`, `docs/demo/` or `README.md` change.
  `requirements-check.yml` and `copilot-setup-steps.yml` are part of the kit for adopting repos and only run on their own paths.
- Conventional Commits, one feature branch per change; fill `.github/pull_request_template.md` (delete its requirements
  checklist when `docs/requirements` is untouched).
