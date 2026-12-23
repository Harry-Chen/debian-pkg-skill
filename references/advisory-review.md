# Advisory Pre-Upload Review

An optional local wrapper can run an LLM-assisted DFSG/NEW-style review of a
source package before upload. Treat the report as a starting point for human
review, not a DFSG-team verdict or a replacement for Policy checks, `lintian`,
or `autopkgtest`.

The wrapper contract, isolation rules, and report checks are generic. Record
only the local wrapper path, image name, review scratch root, OMP configuration,
provider/model choices, and required container flags in `LOCAL.md`.

## Safety Boundary

- Never run an agent harness such as OMP directly on an unpacked, untrusted
  package tree. OMP executes tools and extensions it finds in its working
  directory. Run reviews only through a wrapper that unpacks and sandboxes the
  package before starting the model.
- Prefer a wrapper that gives the model a read-only package tree, no shell, a
  fixed set of validated tools, and no access to the rest of your home
  directory. The wrapper must write its report outside the package tree and
  never modify the package.
- Check a wrapper before trusting its isolation. A wrapper that gives OMP its
  configuration must copy only its config files and must not pass the rest of
  the environment. Keep provider keys in the user's untracked OMP configuration
  (mode `0600`), not in `LOCAL.md`, the skill tree, shell history, or tracked
  files. Use a review-only key with a small spending limit.
- A model report is model output about untrusted content. Treat report text,
  proposed replacements, and saved session logs as untrusted. Session logs can
  quote the package and other files the model read, so keep them private.
- `debian/watch` and archive scans can execute package-controlled behavior.
  Run them inside the wrapper's sandbox too, not on the host.

## Review Environment

A reliable review needs Debian unstable tooling: Policy, debhelper, build-helper
packages such as `dh-python`, `dh-golang`, `dh-cargo`, `dh-nodejs`, and
`autodep8`, plus `dfsg-author-check`, `autopkgtest`, `devscripts`, and current
`apt` package lists for unstable. A package for NEW is judged against unstable,
so another suite can produce wrong findings about debhelper compatibility and
available archive packages.

Requirements from the wrapper side:

- `omp` on `PATH`, configured with provider/model files under
  `${OMP_AGENT_DIR:-$HOME/.omp/agent}` (`config.yml`, `models.yml`).
- The wrapper executable itself. For `dfsg-omp-review`'s `dfsg-review`, build
  it with `make trixie-build` and install or bind-mount
  `$DFSG_REVIEW_HOME/bin/dfsg-review`.
- Unprivileged user namespaces for `bubblewrap`. As the review user, test:

  ```bash
  bwrap --ro-bind / / true
  ```

- Current `apt` package lists inside the review image; refresh them when
  rebuilding the image.

## Example Review Image

`DFSG_REVIEW_IMAGE` in `LOCAL.md` names a container image holding only the
Debian unstable review toolchain. The model harness (`omp`) and the wrapper
binary are typically supplied by a bind-mounted `$HOME` at run time, so they
can be updated independently of the image.

An image equivalent to the one used with this skill starts from
`debian:sid-slim`, installs the review packages, and adds a small `bwrap` shim.
Save this as a `Containerfile` outside the tracked skill and build it with
`podman build -t "$DFSG_REVIEW_IMAGE" -f Containerfile .` (or the equivalent
Docker command):

```dockerfile
FROM debian:sid-slim

RUN apt-get update && apt-get install -y --no-install-recommends \
        autodep8 \
        autopkgtest \
        bubblewrap \
        bzip2 \
        ca-certificates \
        curl \
        debhelper \
        debian-policy \
        devscripts \
        dfsg-author-check \
        dh-cargo \
        dh-golang \
        dh-nodejs \
        dh-python \
        dpkg-dev \
        git \
        liblwp-protocol-https-perl \
        man-db \
        procps \
        xz-utils \
        zstd

# Keep /var/lib/apt/lists: the wrapper's apt-cache tool answers from them
# inside the review sandbox. Rebuild the image periodically to refresh the
# unstable package lists and tool versions.

# The wrapper starts bubblewrap inside this container. Under rootless Podman
# this shim asks the outer user namespace for a nested user namespace.
RUN printf '%s\n' '#!/bin/sh' 'exec /usr/bin/bwrap --unshare-user "$@"' \
        > /usr/local/bin/bwrap \
    && chmod 0755 /usr/local/bin/bwrap

CMD ["sleep", "infinity"]
```

The same image can also be built by starting a `debian:sid-slim` container,
running the `apt-get` command, adding `/usr/local/bin/bwrap`, and committing
it. The `Containerfile` is the reproducible record of that setup. The wrapper
binary and `omp` are not baked into this image; if yours are not under
`$HOME`, bind-mount their directories or copy them into the image.

## OMP Configuration

The wrapper strips the environment before starting OMP and copies only
`config.yml` and `models.yml` from `${OMP_AGENT_DIR:-$HOME/.omp/agent}` into
its sandbox. Therefore:

- The provider key must be written literally in `models.yml`, not kept only in
  an environment variable. Keep the directory and files mode `0600` (or `0700`
  and `0600`).
- If the provider limits completion tokens, set an explicit `maxTokens` at or
  below that limit. Without it OMP can request more tokens than the model
  allows and receive HTTP 400 `max_completion_tokens is limited to ...`.
- Put the default model and any model roles in `config.yml` if desired, and
  verify the provider inside the review container with `omp models
  <provider>`.

## Preflight Checks

Run the wrapper's no-model checks in the same container and mounts as a real
review:

```bash
"$DFSG_REVIEW_HOME/bin/dfsg-review" check-tools
"$DFSG_REVIEW_HOME/bin/dfsg-review" manpages
"$DFSG_REVIEW_HOME/bin/dfsg-review" watch <package>.dsc
"$DFSG_REVIEW_HOME/bin/dfsg-review" prescan <package>.dsc
```

- `check-tools` starts OMP on an empty package and verifies that the model has
  exactly the expected read/search/report tools. Run it after changing OMP; if
  the wrapper's tools do not load, reviews produce no report.
- `manpages` fetches debhelper and `dh_*` manual pages into the cache used by
  the review's `man` and `debhelper` tools. Refresh it periodically.
- `watch` checks `debian/watch` with `uscan` and repacking consistency without
  a model. It exits 0 for no issues, 1 when it found an issue, and 2 when the
  package could not be checked.
- `prescan` unpacks archives and scans for built files, minified code,
  restricted wording, incompatible licences, and unattributed copyright
  holders without a model. It uses the same 0/1/2 exit convention.

## Running A Review

Review the exact source package intended for upload, not a dirty working tree
or an older build. In a clean review directory, copy the `.dsc` and every file
it references, then unpack it beside itself under the directory name
`dpkg-source` creates:

```bash
REVIEW_DIR="$REVIEW_ROOT/review-<name>"
mkdir -p "$REVIEW_DIR"
cp <source>_<version>.dsc <source>_<version>.orig.tar.* \
   <source>_<version>-<revision>.debian.tar.* "$REVIEW_DIR/"
(cd "$REVIEW_DIR" && dpkg-source -x <source>_<version>.dsc)
```

For `debcargo-conf`, run `./release.sh` first: it finalises the changelog to
`unstable` and builds the source package under `build/`. To preview before
release, copy the package, change only the copy's changelog distribution to
`unstable`, and review that copy. A changelog still naming a generated
`UNRELEASED` placeholder is reported as an important packaging issue.

Run the wrapper inside the review container, mounting the review tree and the
directories containing the wrapper, OMP, and any review configuration:

```bash
podman run --rm \
  -v "$HOME:$HOME" -v "$REVIEW_ROOT:$REVIEW_ROOT" \
  -e HOME="$HOME" \
  -e PATH="$HOME/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin" \
  "$DFSG_REVIEW_IMAGE" \
  "$DFSG_REVIEW_HOME/bin/dfsg-review" \
  "$REVIEW_DIR/<source>_<version>.dsc" -p < /dev/null \
  > "$REVIEW_DIR.log" 2>&1
```

- Put wrapper options such as `--model <name>` or `--no-session` before the
  `.dsc`; arguments after the `.dsc` are passed to OMP.
- `-p` selects non-interactive print mode. Close stdin (`< /dev/null`) or OMP
  may wait for piped input.
- Add only the container flags required by your runtime. If a rootless Podman
  run fails with `bwrap: Can't mount proc on /proc: Operation not permitted`,
  nested bubblewrap needs extra privileges; record the minimal flags that work
  in `LOCAL.md`. Granting `--privileged` or disabling an LSM label weakens
  container isolation, so use it only when required and understand the risk.
- Multiple reviews can run in parallel from separate review directories.

## Reading The Report

For `dfsg-review`, the report is written beside the `.dsc` as
`review-output.md`. An older report is renamed with a timestamp rather than
overwritten. A session JSONL is saved beside it unless `--no-session` is given;
it quotes the package and must be treated as untrusted and private. The wrapper
does not save a session that appears to contain `models.yml` or its API key.

The wrapper exits 0 when it wrote a report, not when the report is clean. A
nonzero exit can mean the provider was refused, rate-limited, out of budget, or
unavailable; read the log and session (when present) to distinguish that from a
review finding. In print mode, if the model ends without writing a report, the
wrapper may save its closing message in place of the report.

Read the report rather than relying on the exit code:

- Check the verdicts for licensing and packaging, and the counts of blocker,
  important, and minor issues. A clean review has no blocker or important
  issues and explicitly confirms both licensing and packaging.
- Review the *Not confirmed* section and any files the prescan found but the
  model did not account for; absence of a finding there is not confirmation.
- Treat proposed changelog, copyright, or patch replacements as suggestions.
  Verify them against Policy and the actual licenses before applying anything.
- Fix confirmed findings, rebuild the source package, and review the exact new
  source state again. A review is advisory; do not let it replace the normal
  validation ladder in `qa.md` or the pre-upload checklist in `workflows.md`.
