# Adam's fork of open-pstack

This fork is the pinned source for the pstack plugin on Adam Vellequette's Claude Code and Codex lanes. Lauren Tan's official pstack (`cursor/plugins/pstack`) is the source of truth for content; `ericlitman/open-pstack` supplies the Claude Code and Codex translation.

- **Install ref:** branch `adam/release`. `main` mirrors `ericlitman/open-pstack` and carries no local change.
- **Sync rule:** a deliberate diff, never a blind pull. On a branch cut from `adam/release`, run `scripts/sync-port.sh <port-tag> <fork-version>`: it merges the port release, resolves every file that needs no judgment, stamps the version, and lists the files left to read. Resolve those, add the `CHANGES.md` section the static check requires, re-run the checks, open the PR, then reinstall.
- **Design brief:** `~/.agents/harness/docs/design/pstack-front-door.md`.

## Local patches

| # | File | Change | Why |
|---|---|---|---|
| 1 | `plugins/pstack/hooks/session-start` | The poteto-mode mandate prints only while `~/.agents/pstack-front-door.on` exists (override: `PSTACK_FRONT_DOOR_FLAG`). | The kit installs before the front door switches. One file turns the router on or off for every lane, and is the stop switch afterwards. |
| 2 | `plugins/pstack/skills/correct/SKILL.md` | Drops `disable-model-invocation: true` from the frontmatter. | The router must be able to call it (decided 2026-10-04). Since port v1.8.0 the skill itself, `benchmark-checklist`, and `principle-explain-the-number` come from upstream. |
| 4 | `scripts/front-door.py`, `plugins/pstack/.front-door.json`, every `SKILL.md`, `skills/*/agents/openai.yaml` | `front-door.py passive` makes every skill explicit-only (Claude Code: `disable-model-invocation: true`; Codex: `allow_implicit_invocation: false`) and adds a read-by-path note to the router. `front-door.py active` restores the port byte for byte. The release branch shipped passive until the front-door switch on 2026-10-05; it is active since (the commit that made it so says so). | Installed skills must not steer running lanes before the front door switches. The safety review (2026-10-04) found the port lets every skill start on its own. |
| 6 | `plugins/pstack/skills/poteto-mode/scripts/orch/` (`orch.ts`, `store.ts`, `orch.test.ts`), `scripts/package.json`, the verifier's `registry.json` and `shipped-tools.md`, `references/codex-tools.md`, `docs/reference.md` | Kept after Cursor pstack 0.15.36 and port 1.17.0 deleted them with the agentic Orchestrate playbook; the test list keeps `orch`, the verifier maps `scripts/orch/**` to `tools`, and the docs that list the shipped scripts name it. | The harness's `chief-of-staff` skill runs its program against this store CLI (`PSTACK_ORCH`). The playbook text no longer names it. Dropping the files is Adam's call, after the chief-of-staff runtime moves off them. |
| 5 | `scripts/cloud-setup.sh`, `tests/cloud-setup-test.sh` | New files. The script installs the kit into a Claude Code cloud session as the personal skills-directory plugin `pstack@skills-dir`. | A cloud session loads no plugin from the Mac or from a repo's settings. See "Cloud sessions" below. |
| 8 | `plugins/pstack/skills/statechart-diagram/`, `plugins/pstack/hooks/after-statechart`, `plugins/pstack/hooks/hooks.json`, `plugins/pstack/skills/statechart/SKILL.md` | New skill and hook. `/statechart-diagram` draws a `/statechart` chart as a hand-drawn plate; the `PostToolUse` hook asks for it once the statechart runner has written `chart.mmd`, and `/statechart`'s hand-off asks for it too. | A chart the owner keeps is a drawing, not Mermaid text; the chain runs without anyone remembering to ask (decided 2026-11-02). |
| 7 | `.claude/skills/verify-open-pstack/` | `REPO` is this fork. `features/formal.ts` holds the recipes for the two formal verification skills, `skill-invocation:poteto-mode` runs a route-only case, a skill's `agents/openai.yaml` selects its Codex invocation surface, and `FORK.md`, `TEAM-INSTALL.md`, the operator scripts and the cloud-setup test are non-runtime paths. With `--account-router` and `--native-model`, `scripts/routing.ts` runs each native session through the harness account router and its `pstack-verify-run` launcher and checks the admission and completion receipts; `harness.ts` and `io.ts` carry the auth-link cleanup and cancellation handling that go with it. Dependency: `~/.agents/harness/scripts/account-router` and `pstack-verify-run`. The two formal cases run Claude with `bypassPermissions` inside their fixture, as the port's setup cases do, because Claude Code 2.1.316 refuses a `Write` under any `.claude/skills/` folder in `dontAsk` mode; a routed Claude run therefore cannot select them, while a routed Codex run can. | The verifier publishes live-gate evidence only to this fork and must exercise the surfaces the fork ships. |

Last upstream sync: port release `v1.21.0`, merged 2026-11-26, with selected Cursor pstack changes from 0.15.37 to 0.15.48 layered on top (the November 26, 2026 update below). Patch 3 (the two router index lines) is retired: upstream's router names both skills.

## The front-door switch (slice 4 of the brief)

1. `python3 scripts/front-door.py active`, commit, push `adam/release`, reinstall on every lane.
2. `touch ~/.agents/pstack-front-door.on`.

To stop: remove the flag file. To go fully passive again: `front-door.py passive`, push, reinstall.

## Cloud sessions (slice 8 of the brief)

A Claude Code cloud session (claude.ai/code, a routine, `claude --cloud`) starts in a fresh VM. It loads no plugin from the Mac and none that a repo's settings declare. `scripts/cloud-setup.sh` puts the kit there: a cloud environment runs it before Claude Code starts, and the session then has `/pstack:<name>` as on a Mac lane.

### Install, once per Claude account

Environments belong to one claude.ai account. Do these steps signed in to each account that runs cloud sessions.

1. Copy the script: `pbcopy < scripts/cloud-setup.sh`
2. Open claude.ai/code. Select the cloud icon with the environment's name, above the message box. Select **Cloud**, hover the environment, select its settings icon.
3. Paste into **Setup script**. Keep network access at **Trusted**. Save.
4. Start a new cloud session in that environment and type `/pstack:bro`. It restates the last message in plain words.

Routines and `claude --cloud` use the same environments, so they need no extra step.

### Reference

- **What installs:** `plugins/pstack` from `adam/release`, copied to `~/.claude/skills/pstack` in the VM. The file `.cloud-kit` in that folder records the repo, branch, and commit.
- **Result line:** the setup log ends with `pstack-cloud-setup: installed <sha> ...` or `pstack-cloud-setup: SKIPPED, <reason>`. The script always exits 0, so a failed install never blocks a session.
- **Updates:** the environment caches the VM after setup. It reruns the script when the pasted text changes and after about seven days. To pull a new kit sooner, change the date in the script's header comment in the pasted copy.
- **Passive:** the kit installs exactly as the branch ships it. While the branch is passive, a person can type `/pstack:<name>`; no agent starts a skill on its own, and a routine whose prompt is only a skill name does not run it. The session hook prints nothing in the cloud because the VM has no flag file. Turning the router on in the cloud belongs to slice 4.
- **Not covered:** rules. A cloud session reads only the cloned repo's own `CLAUDE.md`, `AGENTS.md`, and `.claude/rules/`. The harness on the Mac does not reach it.
- **Secrets:** none. The fork is public, and anyone who can use an environment can read its setup script.
- **Test:** `bash tests/cloud-setup-test.sh`.
- **Codex cloud:** no step yet. OpenAI's docs say a cloud task loads skills stored in the repository and does not sync personal skills. They do not say whether an environment's install script can place skills in `$HOME/.agents/skills`. That needs a probe in a real Codex cloud task.

## October 19, 2026 update

This candidate uses released Open Pstack 1.15.0 at `39cb5e4a4d3c03e432a0dc840bcfdae0856166ac` and the shared skill changes from Cursor pstack 0.15.28 at `d457567332aa6989e753ea289f30ea2bfbc80bc0`. It is versioned `1.15.0-adam.20261019` to distinguish the fork from the released port.

The import adds create-formal-verification-skill and maintain-formal-verification-skill, updates their help and setup entry points, and includes the ketchup, sharpen and TypeScript changes since 0.15.25. Both new skills remain explicit-only in Claude and Codex. The setup offer follows the port's existing model probes and behavioral smoke; the port's installation instructions and provider mapping remain. The Cursor-only make-bot-ui, plugin manifests and guide are not installed. The router's name correction is already present in the port.

The original formal skill bodies are retained byte for byte. Their verification scope, mutation checks, reporting duties and prohibition on product edits remain intact. The shared model sheet, front-door flag, gated session hook and cloud installer are retained.

The repository-local verifier publishes only to this fork. Its feature map includes both formal skills and their Codex invocation policies. The Windows hook check first verifies silence without the fork's flag, then creates a run-owned flag before exercising the enabled hook. It never changes the operator's flag.

## November 1, 2026 update

This candidate merges released Open Pstack 1.16.0 at `dc9d157276ff9c3fdf1e4a8d3e39e714debef8b1` (Cursor pstack 0.15.29) into `adam/release`, then layers Lauren Tan's skill changes from 0.15.30 to 0.15.36 at `ae5650febf4320793844c12c4adaa937f417f8da`. It is versioned `1.16.0-adam.20261101`.

The merge keeps every fork patch in the table above and takes the port's 1.16.0 content: the 0.15.29 sync, Claude Haiku 5.5 lanes, foreground subagent waits, quiet setup reruns, the transcript folder encoding fix and the comment sweep. The layer adds `statechart` and `ketchup-video`, the adversarial `interrogate`, the agentic Orchestrate playbook, the arena cross-judge rule, and the smaller changes `CHANGES.md` lists. `UPSTREAM.md` records each commit left out and why.

Two decisions differ from the October 19 state. The orch store CLI stays as patch 6, because the harness's chief-of-staff skill depends on it. `create-formal-verification-skill` follows the port and is model-invocable on both harnesses, because setup's offer routes to it by name; its Codex explicit-only policy file is removed. `maintain-formal-verification-skill` stays typed-only on both.

Under the arena cross-judge rule, a pool whose entries are all the parent's provider skips the judge. Adam's sheet pairs Claude with Codex, so a judge always exists. Ashley's Claude-only sheet skips it, and Arena says so in its synthesis note.

The mechanical part of the layer was done with git plumbing (the port's `upstream-audit.py` and `upstream-merge.py` rules re-implemented outside the checkout): 7 paths verbatim, 408 added, 4 deleted, 3 retained, 6 clean three-way merges, 14 hand resolutions, 6 unmapped Cursor manifest and guide paths. The Bun tests, typecheck and static invariants were not run where this candidate was built; they run in the fork's CI on the pull request and must pass before `adam/release` moves.

## November 26, 2026 update

This candidate merges released Open Pstack 1.21.0 at `c0de3509c5f9c5cf24bcb5af13adf5f6e4ebf7c5` into `adam/release`, then adds selected skill changes from Cursor pstack 0.15.37 to 0.15.48 at `b7b93c36be9bcc36a74db438e0fd385d660bc559`. It is versioned `1.21.0-adam.20261126`.

The port now carries its own 0.15.36 translation (1.17.0), so every file the fork changed only for its November 1 layer takes the port's copy, and the fork's provenance files no longer list that layer's choices. Every patch in the table above stays. The merge also brings the port's provider writers, the Muse Code provider, T3 Code and Grok as parent harnesses, and GPT-6 Astra lanes; default roles and panels are unchanged.

The Cursor sync point stays at 0.15.36 (`2776ddd`), as in the port. The layer adds `reframe` (typed-only, as its Cursor source says), the `sharpen` and reflect text, and the `statechart` Windows, SANY-error and parent-border fixes. Cursor's 0.15.37 to 0.15.43 restructuring of `why`, `how`, `reflect`, `architect`, Orchestrate and the shorter playbooks is held: it retires roles that Adam's model sheet assigns and moves the model defaults, and the port's own 1.21.1 backport leaves it out too. The Gemini panel seat changes map to no port line, and Adam's lanes do not use Gemini. `UPSTREAM.md` records each commit and why.

Hand resolutions in the merge: `harness.ts` runs the fork's routed launcher on the Claude and Codex branch beside the port's Grok and T3 sessions; `recipes.ts` checks the T3 and Grok harnesses before the fork's formal and routing recipes; `registry.json` keeps `orch` in `tools`; `package.json` keeps the sync-port test in `static`; the clean merge's duplicate `check-plan` tests are dropped; and `statechart/scripts/test/` leaves the fork, as the port's #262 rule says, because the port's statechart typecheck covers that folder and fails on it.

`scripts/sync-port.sh` now also stamps `plugins/pstack/.grok-plugin/plugin.json`, which port 1.21.0 adds, and skips a manifest that a port release lacks; the static check failed on the unstamped Grok version.

## December 7, 2026 update

Registers `agy:gemini-4-neon` (`low`, `medium`, `high`, `xhigh`, default `high`) in `plugins/pstack/skills/poteto-mode/scripts/runner/registry/models.ts` and points Arena Phase B's completion rule to `provider-dispatch.md` (`plugins/pstack/skills/arena/SKILL.md`), matching upstream `ericlitman/open-pstack` commits `3f9d5426` and `af37a970`. Versioned `1.21.0-adam.20261207`. Default roles and panels are unchanged.

The front door stays active: `python3 scripts/front-door.py status` prints `active`, and no `.front-door.json` manifest or router note exists.
