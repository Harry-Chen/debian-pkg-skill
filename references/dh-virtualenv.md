# dh-virtualenv Packages

Optional conventions for packages built with `dh-virtualenv`. Apply these only
when the repository already uses that helper stack.

## Cross-File Consistency

- `--use-system-packages` in `debian/rules` means the corresponding `python3-*`
  dependencies must appear in both `Build-Depends` and `Depends`.
- The install root in `debian/rules` must match the paths used in
  `debian/*.links`.
- Paths in a service's `ReadWritePaths=` should match directories created by
  the packaging (`.dirs`, rules, or tmpfiles), as described in `systemd.md`.

## Lintian Overrides

Common tags for dh-virtualenv packages include `embedded-library` and
`non-standard-dir-in-usr`, but do not copy these overrides blindly. Add a
narrow override only after confirming the finding is intentional, and include
a comment explaining why:

```text
# dh-virtualenv bundles the virtualenv interpreter/libpython by design.
package: embedded-library
package: non-standard-dir-in-usr
```

Prefer package- or source-specific override files
(`debian/<package>.lintian-overrides` or
`debian/source/lintian-overrides`) and treat lintian as signal, not as a check
to silence.
