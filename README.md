# debian-pkg-skill

An agent skill for Debian package maintenance — clean-chroot local builds, BTS
and package-tracker checks, Debusine QA uploads, lintian, autopkgtest, piuparts,
and the commit/changelog habits used in day-to-day source package work.

The skill is harness-agnostic. The same `SKILL.md` + `references/` content drives
agents under Claude Code, OpenAI Codex, ChatGPT Skills, and tools that read
`AGENTS.md`-style instruction files. Harness-specific install metadata lives
under `agents/`.

The guidance here is operational, not normative. Debian Policy and the relevant
team documentation remain authoritative; adapt the defaults to your own packages
and habits.

## Layout

- `SKILL.md` — entry point. Frontmatter follows the open Agent Skills format
  (`name`, `description`). Body describes the operating model, first checks,
  workflow, and a reference map.
- `LOCAL.md.example` — template for the untracked `LOCAL.md` holding
  environment-specific defaults (builder, arch/suite, upload targets, optional
  local pre-upload review).
- `references/` — focused notes loaded on demand:
  - `policy.md` — Debian Policy, required files, changelog/control/copyright/patch rules.
  - `tools.md` — gbp, pbuilder, sbuild, devscripts, uscan, quilt, pristine-tar.
  - `build-environments.md` — sbuild podman/unshare/schroot setup and chroot/dependency issues.
  - `maintainer-scripts.md` — postinst/prerm/postrm patterns and debhelper rules.
  - `systemd.md` — service hardening baseline and packaged unit consistency.
  - `rust.md` — debcargo/debcargo-conf workflow for Rust crates.
  - `dh-virtualenv.md` — optional dh-virtualenv conventions and overrides.
  - `qa.md` — lintian, autopkgtest, piuparts, reproducibility, build logs.
  - `services.md` — tracker.d.o, BTS, Salsa, Debusine, buildd, mentors.
  - `workflows.md` — bug fixes, new upstream releases, NMUs, backports,
    transitions, FTBFS, pre-upload checklist.
  - `advisory-review.md` — optional wrapper-based LLM advisory review:
    safety boundary, review image recipe, OMP configuration, preflight checks,
    non-interactive invocation, and report handling.
  - `released-suite-updates.md` — routing and procedure for security uploads
    and stable updates to released suites.
  - `extensions.md` — pointers and candidate future reference files.
- `agents/` — harness-specific install metadata (see below).

## Install

### Debian package (system-wide)

The repository includes `debian/` packaging and a GitHub Actions workflow
(`.github/workflows/debian-package.yml`) that builds an installable `.deb`
artifact. Build it locally with:

```bash
sudo apt install build-essential debhelper dpkg-dev fakeroot lintian
dpkg-buildpackage -b -us -uc
```

The resulting package (`../debian-pkg-skill_*_all.deb`) installs the skill
under `/usr/share/debian-skills/skills/debian-pkg-skill` and creates symlinks
from:

- `/etc/claude-code/.claude/skills/debian-pkg-skill`
- `/etc/codex/skills/debian-pkg-skill`
- `/etc/opencode/skills/debian-pkg-skill`

Install it with `sudo apt install ./debian-pkg-skill_*_all.deb`. Package
upgrades update the files behind the symlinks, so the harness links remain
stable. Per-user `LOCAL.md` defaults belong at
`${XDG_CONFIG_HOME:-$HOME/.config}/debian-pkg-skill/LOCAL.md`; see
[Customizing](#customizing).

### Claude Code

Skills live under `~/.claude/skills/` (user) or `.claude/skills/` (project).
Symlink or copy the repository in:

```bash
mkdir -p ~/.claude/skills
ln -s "$PWD" ~/.claude/skills/debian-pkg-skill
```

Claude Code auto-discovers `SKILL.md` and surfaces the skill by name and
description. Invoke implicitly ("inspect this Debian package…") or explicitly
via the skill name.

### OpenAI Codex

Skills live under `~/.agents/skills/` (user), `.agents/skills/` (repository),
or `/etc/codex/skills/` (system-wide admin scope). Symlink or copy the
repository in:

```bash
mkdir -p ~/.agents/skills
ln -s "$PWD" ~/.agents/skills/debian-pkg-skill
```

Older Codex releases also read `~/.codex/skills/` for backward compatibility.
`agents/openai.yaml` provides the Codex and ChatGPT display name and default
prompt and enables implicit invocation on both products.

### OpenCode

OpenCode reads `~/.config/opencode/skills/` globally and `.opencode/skills/`
per project, with compatibility loading from `~/.claude/skills/`,
`~/.agents/skills/`, `.claude/skills/`, and `.agents/skills/`. Symlink or copy
the repository into one of those directories:

```bash
mkdir -p ~/.config/opencode/skills
ln -s "$PWD" ~/.config/opencode/skills/debian-pkg-skill
```

### ChatGPT Skills

In a ChatGPT workspace that supports Skills, upload this directory from the
Skills area and install it for the intended workspace. ChatGPT discovers the
same `SKILL.md` and supporting references, but installation and availability
are managed by the workspace rather than by a filesystem symlink. Use Codex or
another shell-enabled host when the task needs local package files, Debian
builders, chroots, or signing keys.

### Other AGENTS.md-aware tools

For tools that read a top-level `AGENTS.md` (Cursor, Aider, generic CLIs),
point them at this skill by adding a short pointer in your project's
`AGENTS.md`, for example:

```markdown
For Debian packaging tasks, follow the guidance in
`~/agent-skills/debian-pkg-skill/SKILL.md` and the matching
`references/*.md` files. Prefer reading only the reference needed for the
current task.
```

The skill itself does not need an `AGENTS.md` — `SKILL.md` is the entry point
for all harnesses.

## Customizing

Builder choice, default architecture and suite, result and log locations,
commit timing, and upload targets differ between maintainers — and an agent
cannot infer them from the package repository. Record yours in `LOCAL.md`.

From a source checkout:

```bash
cp LOCAL.md.example LOCAL.md
$EDITOR LOCAL.md
```

With the system-wide package, use the per-user config path instead:

```bash
install -d -m 700 "${XDG_CONFIG_HOME:-$HOME/.config}/debian-pkg-skill"
install -m 600 /usr/share/debian-skills/skills/debian-pkg-skill/LOCAL.md.example \
  "${XDG_CONFIG_HOME:-$HOME/.config}/debian-pkg-skill/LOCAL.md"
$EDITOR "${XDG_CONFIG_HOME:-$HOME/.config}/debian-pkg-skill/LOCAL.md"
```

The skill reads `${XDG_CONFIG_HOME:-$HOME/.config}/debian-pkg-skill/LOCAL.md`
first, then falls back to `LOCAL.md` beside `SKILL.md` for source checkouts.
`LOCAL.md` is git-ignored, so forks do not carry each other's build
environment. `SKILL.md` and the `references/` reference it but never depend on
it: with no `LOCAL.md` present, the skill inspects the repository configuration
and asks instead of guessing.

`LOCAL.md.example` includes an anonymised copy of one maintainer's important
local choices, including the builder configuration, editor quirk, workspace
paths, upload policy, review container image, and OMP provider settings.

Everything that is not environment-specific — Debian policy, tool behaviour,
upload safety rules, workflow structure, and wrapper/review mechanics — belongs
in the topical reference file rather than in `LOCAL.md`, so every fork benefits
from it. Keep the reference map small and the rules concrete.
