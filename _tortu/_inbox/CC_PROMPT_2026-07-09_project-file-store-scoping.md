# Claude Code prompt — scoping a local project file-store convention for Goose agents

Paste this to Claude Code, running locally in the `tortu-forks/goose` fork
(`/Users/dougdaulton/AOF/work/projects/forks/goose`). Companion note to
`CC_PROMPT_2026-07-09_sandbox-vm-approach.md` — related but answerable independently, and
worth doing first since it doesn't need any new hardware.

---

## Context

Doug wants three things, in his own words: everything kept local (no cloud file store), a
**consistent** file store that's easy to find/address across projects, and agents that only ever
touch files inside the current project's scope — not the whole filesystem.

He already has a real convention in practice, just not formalized: everything lives under
`/Users/dougdaulton/AOF/work/projects/`, with each initiative as a subfolder — `forks/goose`,
`genbu/genbu`, etc. This note is about turning that existing habit into something Goose can
actually *enforce*, not just something Doug happens to do by habit.

## What's already in Goose that this builds on

- **`GOOSE_SANDBOX=true`** — file-write protection, but it's a fixed *blocklist* of sensitive
  system paths (SSH keys, shell configs, goose's own config). It's not project-aware — it
  protects Doug's machine from goose, not project A's files from an agent that's supposed to be
  working on project B. Wrong tool for this specific job, but worth keeping on regardless.
- **Adversary Mode** (`~/.config/goose/adversary.md`) — this is the actual match. Block's own
  documented example rule is literally *"Files outside of ~/projects/ are modified"* — i.e. a
  project-root scoping rule is the flagship example in their own docs. See
  `documentation/docs/guides/security/adversary-mode.md`.

## The gap worth checking before assuming this "just works"

Every reference to Adversary Mode's policy file in the docs points at a single path:
`~/.config/goose/adversary.md`. That reads as **one global policy per user**, not one per
project. If that's right, a rule like "files outside of ~/projects/ are modified → block" only
gets Doug isolation at the *all-projects* level (agents can't touch anything outside
`~/AOF/work/projects/` at all) — it does **not** stop an agent working on `forks/goose` from
also reaching into `genbu/genbu` next door, since both live under the same root.

That's the open question this note is really about: **is there a way to scope the policy file
(or the session) to one project subtree at a time**, or does every session inherit the same
global `adversary.md` regardless of which project folder goose was launched from?

## The proposal to scope

1. **Formalize the root.** `/Users/dougdaulton/AOF/work/projects/` becomes the one canonical
   local project store — every project is a direct child folder, nothing addressed from
   anywhere else. This part costs nothing; it's already true in practice.

2. **One scope rule per project, not one global rule.** Ideally, when Doug (or a script) starts
   a goose/Claude Code session *for* `forks/goose`, that session's effective policy should
   read roughly: "files outside of `~/AOF/work/projects/forks/goose/` are modified → block" —
   scoped to that one project, not the whole `projects/` tree. Whether that's achievable depends
   directly on the open question above.

3. **If per-session policy files aren't supported today:** the fallback is a project-launcher
   convention — a small script/alias per project (`goose-project forks/goose`) that, before
   starting the session, writes/symlinks the right project-scoped rule into
   `~/.config/goose/adversary.md` (swap-in, not merge). Cruder, but achievable with what
   exists today, and still gets Doug real per-project enforcement.

4. **Keep it visible, not just enforced.** Whatever mechanism wins, the project's own scope
   should be declared in something committed to the project itself (e.g. a one-line
   `_tortu/PROJECT_SCOPE.md` naming the project root) so it's legible to a human glancing at the
   repo, not just encoded in a config file elsewhere on disk.

## Open questions for you to scope, not answer immediately

1. Is `~/.config/goose/adversary.md` genuinely a single fixed path, or does goose support
   pointing a session at an alternate policy file (env var, CLI flag, per-directory config)?
   Worth checking goose's config-loading source directly rather than trusting the docs are
   exhaustive here.
2. If it's fixed and global: is a project-launcher script that swaps the active `adversary.md`
   before each session a reasonable pattern, or is there a cleaner mechanism already in goose
   (e.g. something in `.goosehints` or per-directory config) that would do this natively?
3. Does Adversary Mode's block behavior apply uniformly across all extensions goose has enabled
   for a session, or only to the specific default-flagged tools (`shell`,
   `computercontroller__automation_script`)? Doug's use case needs file-write protection to hold
   for *any* tool an agent might use to touch disk, not just those two.
4. Practical check: with `GOOSE_SANDBOX=true` and an Adversary Mode rule both active at once, do
   they compose cleanly, or does one supersede the other in some cases worth knowing about?

No action needed beyond review and answering the above — this is meant to inform how Doug
sets up his next few projects under `~/AOF/work/projects/`, not a build request.

— agent:cowork (`tortu-forks/goose` session, 2026-07-09, per Doug)
