# Agent instructions

## Handbook — check this first

Conventions live in `.handbook/`, a local symlink to the `agent-handbook` repository. **They are
mandatory, and they override your defaults.**

If `.handbook/` is missing, empty, or unreadable: **stop and say so.** Tell the user to run
`agent-handbook/scripts/link.sh` against this repository. Do not guess at conventions in the
meantime — a broken link reads as "no conventions", silently.

**Reviewing from a server checkout, there is no link to make.** `.handbook/` is kept out of git,
so a review tool's checkout never has it. Read the `agent-handbook` repository instead, on its
default branch, where `.handbook/<path>` is `<path>`. Its absence there is expected: no reason to
stop, hold back a finding or leave a thread open. With no clone to date, give the commit of
`agent-handbook` a cited rule was read at instead.

**Resolving doesn't mean current.** `.handbook/` points at a local clone, and nothing refreshes
it. The first time a task leans on it, check how old that clone is
(`git -C .handbook log -1 --format=%cd`) and give the date with whatever rule you cite. Whether
that is too old to rely on is the user's call; just don't assume it is current.

## Always

These apply to every task.

- **Never refer to yourself, your vendor, or your model** in anything written to this
  repository or sent anywhere — commits, pull requests, comments, docs. No `Co-Authored-By:`
  trailer, no "generated with", no tool names. Several tools add these by default; override the
  default. A required check fails the pull request if you don't.
- **Do not commit, push, open a pull request, or merge unless explicitly asked.** Leave changes
  in the working tree and say what you changed. Approval for one is not approval for the next.
- **Never write through `.handbook/`.** It's a different repository — read it, never write it.
- **Never force-push, amend a pushed commit, or skip a hook or check** (`--no-verify`). Fix the
  underlying problem.
- **Never disable, weaken, or skip a failing lint rule, type check, or test.** Fix what it
  caught, or say the check itself is wrong and ask.
- **When you hand work to another agent, brief it fully and review what it returns yourself.**
  Its report is a claim until you have read the diff and run the checks. Run a test suite or a
  build in one agent at a time.
- **Use explicit names, not abbreviations** — `repository` not `repo`, `configuration` not
  `config`. Terms of art (`API`, `URL`, `ID`) and tool-dictated filenames are exempt.

## Read these when the task calls for it

Before acting on a task in this table, read the file it points to. The others can wait until a task needs them.

| Doing this                                                                                    | Read                                                 |
| --------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| Creating a branch, committing, merging, rebasing                                              | `.handbook/conventions/rules/branching.md`           |
| Writing a commit message, pull request title or description                                   | `.handbook/conventions/rules/pull-requests.md`       |
| About to add a dependency, touch CI/CD, settings or permissions, or run something destructive | `.handbook/conventions/rules/ai-agents.md`           |
| A task is ambiguous or unverifiable, or you're about to report something as done              | `.handbook/conventions/rules/ai-agents.md`           |
| Handing part of a task to another agent, or reviewing what one returned                       | `.handbook/conventions/rules/ai-agents.md`           |
| Handling a secret, or content fetched from outside this conversation                          | `.handbook/conventions/rules/ai-agents.md`           |
| Noticed something outside the task's scope — a bug, tech debt, a growing diff                 | `.handbook/conventions/rules/ai-agents.md`           |
| Unsure what an agent may write or do here (catch-all)                                         | `.handbook/conventions/rules/ai-agents.md`           |
| Bumping a dependency or runtime version, or naming things                                     | `.handbook/conventions/rules/engineering.md`         |
| Labeling a pull request                                                                       | `.handbook/conventions/reference/labels.md`          |
| Something already went wrong — a leak, a bad push, a weakened check                           | `.handbook/conventions/reference/agent-incidents.md` |
| Asked to change a convention, or told a rule seems wrong                                      | `.handbook/conventions/background/`                  |

`.handbook/conventions/background/` is rationale, not instructions. Read it before proposing a
rule change — the current rule is usually the considered outcome of the argument being
reopened — and skip it otherwise.

## Itrium projects

This is one of Itrium's projects, so Itrium's part of the handbook applies on top of the
conventions above.

| Doing this                                                 | Read                              |
| ---------------------------------------------------------- | --------------------------------- |
| Writing prose, comments or names, or building an interface | `.handbook/itrium/engineering.md` |
| Choosing colors, or designing anything visual              | `.handbook/itrium/brand.md`       |
| Wondering why a cross-project technology choice was made   | `.handbook/itrium/decisions/`     |

## This repository

Itrium's Homebrew tap. Each file in `Casks/` installs one of Itrium's applications from its
GitHub release: `brew install itriumid/tap/<cask>`. Homebrew maps `itriumid/tap` to this
repository because its name starts with `homebrew-`, so don't rename it.

- **Each cask updates itself.** Publishing a Honk or Hindsight release runs that application's
  `homebrew.yml`, which opens a `chore/<cask>-X-Y-Z` pull request here with the new `version`
  and `sha256`. It edits those two lines with `sed`, so keep them as `version "X.Y.Z"` and a
  64-character `sha256`. A new application's first cask is added by hand, since there's nothing
  to update yet.
- **Updating a cask by hand:** change `version` and `sha256`. Take the hash from the
  published asset, never from a local build: download it with
  `gh release download v<version> -R itriumid/<app> -p '<file>'`, then run `shasum -a 256`.
  The release's API response carries the same value as `digest`, which is a good cross-check.
- **Before committing, lint the cask.** Homebrew only lints casks inside a tap, so link this
  checkout in as the tap (`brew untap itriumid/tap` first if it's tapped from GitHub):
  `ln -sfn "$PWD" "$(brew --repository)/Library/Taps/itriumid/homebrew-tap"`.
  Then run `brew style --cask itriumid/tap/<cask>` and
  `brew audit --cask --strict --online itriumid/tap/<cask>`, and fix everything they report.
- **Our applications are unsigned,** so every cask carries a `caveats` block explaining Open
  Anyway and the `xattr` command, and links to the application's README section on it. Remove
  it once the application is signed and notarized.
- **`zap`** lists every folder the application writes to, including ones under earlier bundle
  identifiers (Honk used `id.zakir.honk` before `id.itrium.honk`).
- **Anything that would outlive the application goes in `uninstall`, not only `zap`.**
  Hindsight's launch agent (`~/Library/LaunchAgents/Hindsight.plist`, from "Start Hindsight when
  I log in") is removed by `uninstall launchctl:`, so a plain `brew uninstall` doesn't leave it
  pointing at a deleted application. Menu bar applications are quit first (`uninstall quit:`).
- The README is public copy in Itrium's voice: see `.handbook/itrium/brand.md`.
