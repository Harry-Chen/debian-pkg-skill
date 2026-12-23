# Build Environments

Builder choice is a per-maintainer setting; record the actual default
invocation in `LOCAL.md`. The recipes below are common ways to set up clean
`pbuilder`/`sbuild` environments.

## sbuild with podman

Uses a cached container image for fast rebuilds.

```bash
# Create image once
mmdebstrap --variant=minbase sid | podman import - debian-sid

# Configure ~/.config/sbuild/config.pl
$distribution = 'sid';
$chroot_mode = 'autopkgtest';
$autopkgtest_virt_server = 'podman';
$autopkgtest_virt_server_options = ['localhost/debian-sid'];
$autopkgtest_opts = ['--shell-fail', '--apt-upgrade'];

# Build
sbuild --no-clean-source
```

## sbuild with unshare

No root needed for the build chroot once the unshare tarball exists.

```bash
# Create the unshare tarball
sbuild-createchroot --chroot-mode=unshare \
  --make-sbuild-tarball ~/.cache/sbuild/sid-amd64.tar.gz \
  sid $(mktemp -d) http://deb.debian.org/debian

# Configure ~/.config/sbuild/config.pl
$distribution = 'sid';
$chroot_mode = 'unshare';

# Build
sbuild --no-clean-source
```

## sbuild with schroot

Traditional chroot backend.

```bash
sudo sbuild-createchroot sid /srv/chroot/sid-amd64 http://deb.debian.org/debian
sbuild -d sid --chroot /srv/chroot/sid-amd64 --no-clean-source
```

Use the mirror already configured on the system rather than copying
`deb.debian.org` blindly; see `tools.md` (*Chroot Mirrors*).

## Dependency And Chroot Issues

- `dpkg-checkbuilddeps` runs on the host before entering the chroot. Use
  `sbuild --no-clean-source` to skip the host-side clean that triggers it.
- Chroot builds that install build dependencies need `deb-src` entries in the
  chroot's apt sources.
- Missing `librust-*` packages must be uploaded to the archive first, or the
  package must build with vendored Cargo dependencies; see `rust.md`.
- For dependency availability checks:

  ```bash
  apt-cache show <package>
  apt-cache search <pattern>
  ```

- For source changes when `debian/source/format` is `3.0 (quilt)`, use the
  quilt workflow in `tools.md`; do not patch files outside the patch queue.
