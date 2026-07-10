# Claude Code prompt — reviewing a rack-hardware sandbox approach for Goose agents

Paste this to Claude Code, running locally in the `tortu-forks/goose` fork
(`/Users/dougdaulton/AOF/work/projects/forks/goose`). This is a summary/scoping request, not a
build request — Doug wants your review and technical due diligence before committing time to
standing up hardware for this.

---

## Context

Doug wants Goose (on the way to becoming Genbu) to eventually support Cowork-style agent sessions
— but fully local, no cloud dependency, and with real isolation for anything an agent runs on his
behalf. He also has a rack of small desktop PCs on his own network and wants to dedicate at least
one of them as a place agent sandboxes actually run, rather than running everything directly on
his Mac Mini.

This note summarizes where that conversation landed — the goal is for you to sanity-check the
approach, flag anything that's wrong or missing, and scope what it would actually take to
prototype, before Doug invests time provisioning a rack box for it.

## What's already in Goose that this builds on

Worth confirming you're aware of all of these, since the proposal below assembles them rather
than replacing them:

- **`GOOSE_SANDBOX=true`** — macOS-only, uses `sandbox-exec` (seatbelt) to enforce file-write
  protection on sensitive paths (SSH keys, shell configs, goose config) and forces all outbound
  network through a local egress proxy filtered by `~/.config/goose/sandbox/blocked.txt` (a
  domain *blocklist*, live-reloaded, no restart needed). Also blocks tunneling tools and raw
  sockets to prevent proxy bypass. See `documentation/docs/guides/sandbox.md`.
- **Adversary Mode** — a second, independent AI reviewer that watches risky tool calls (`shell`,
  `computercontroller__automation_script` by default) against a plain-English policy file at
  `~/.config/goose/adversary.md`. Fails open if the reviewer itself errors. Block's own
  documented example rules include "files outside of ~/projects/ are modified" and "network
  request goes to a domain not in: github.com, npmjs.org, pypi.org" — i.e. this is the mechanism
  for expressing folder/domain scoping today, judgment-based rather than kernel-enforced. See
  `documentation/docs/guides/security/adversary-mode.md`.
- **Container Use MCP** (`dagger/container-use`, already documented as a goose extension in
  `documentation/docs/mcp/container-use-mcp.md` and `documentation/docs/tutorials/isolated-
  development-environments.md`) — gives goose Docker-based, git-branch-isolated dev
  environments. Built on the Dagger engine underneath.

## The proposal: point Container Use at a remote engine on the rack

Dagger (the engine container-use is built on) has a documented mechanism for exactly this: the
`_EXPERIMENTAL_DAGGER_RUNNER_HOST` environment variable, set on whichever machine is running the
Dagger *client* (i.e. wherever Goose/container-use is invoked from), pointing at a remote engine
over `tcp://<address:port>` (also supports `kube-pod://`, `unix://`, container-based targets).
Reference: https://docs.dagger.io/reference/configuration/custom-runner/

So the shape is:

1. Pick one rack machine, install Docker + the Dagger engine, run it as a persistent service.
   This becomes the dedicated sandbox host — it doesn't need to be powerful, just always-on.
2. On whichever machine actually runs Goose (Mac Mini today, could be anything later), set
   `_EXPERIMENTAL_DAGGER_RUNNER_HOST=tcp://<rack-host>:<port>` before container-use's MCP server
   starts. In theory this transparently redirects every `environment_create`/`environment_config`
   call to provision on the rack box instead of locally — **this needs to actually be verified**,
   see "Open questions" below.
3. **Security note directly from Dagger's own docs**: the wire is *not* encrypted by Dagger
   itself — it relies entirely on the transport being trusted. Given Doug's explicit no-cloud-
   egress requirement, this connection should only ever traverse his own LAN, or better, an
   encrypted overlay (WireGuard, or Tailscale accepting that its coordination server touches the
   internet for key exchange even though actual traffic stays peer-to-peer). Do not expose this
   port without one of those in place.

## Defense in depth — the container isn't the only boundary

Even with a container as the outer isolation layer, apply `GOOSE_SANDBOX`-equivalent boundaries
*inside* it too (or an `adversary.md` scoped to whatever path the sandbox mounts) — a disposable
container is still a real machine with real resources and real LAN access for its lifetime; don't
rely on "it gets torn down eventually" as the only control.

## The git mechanics — how work escapes an ephemeral remote container safely

This came up explicitly and is worth getting right: a commit made inside the container only
exists in that container's local `.git` object database until it's pushed somewhere durable. The
correct sequence is **run tests → confirm passing → commit → push → then tear down** — not
"tear down, then commit," which would just delete the work. The push target does not need to be
GitHub — it can be a bare repo on Doug's own Mac or the rack box itself, keeping the entire
experimentation loop off the internet entirely. Only the eventual PR step (Doug's call, per the
existing PR workflow) needs to touch GitHub at all.

## Open questions for you to scope, not answer immediately

1. Does `_EXPERIMENTAL_DAGGER_RUNNER_HOST` actually work cleanly with container-use's MCP server
   as shipped, or does container-use hardcode a local Docker socket assumption somewhere? Worth a
   quick read of the container-use source before assuming this "just works."
2. What's the minimum viable way to stand up the Dagger engine on a rack box — is there an
   official install path, or does it need to be built from source?
3. Is `_EXPERIMENTAL_DAGGER_RUNNER_HOST` stable enough to depend on, given the `_EXPERIMENTAL_`
   prefix? Worth checking Dagger's release notes / issue tracker for how long that's been around
   and whether it's actively maintained or a half-abandoned escape hatch.
4. What would a minimal WireGuard (or equivalent) setup between the Mac Mini and one rack box
   look like, scoped to just this traffic?

No action needed beyond review and answering the above — Doug will decide whether to actually
provision hardware based on what you find.

— agent:cowork (`tortu-forks/goose` session, 2026-07-09, per Doug)
