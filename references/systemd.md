# Systemd Services

## Hardening Baseline

A strong default for a long-running packaged daemon is:

```ini
[Service]
User=__PKG__
Group=__PKG__
ExecStart=/usr/bin/__PKG__
Restart=on-failure
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
ReadWritePaths=/var/log/__PKG__ /var/lib/__PKG__
ReadOnlyPaths=/etc/__PKG__
EnvironmentFile=-/etc/default/__PKG__
```

Adjust the directive values to what the service actually needs. In particular,
`ReadWritePaths=`, `ReadOnlyPaths=`, and `EnvironmentFile=` must match the
paths packaged in `debian/`; do not copy hardening options that make the
service unusable or expose paths it does not need.

## Packaging And Integration

- Let `dh_installsystemd` install and enable units; it injects service
  stop/restart handling into `#DEBHELPER#`. Do not manually stop services in
  `prerm`.
- The leading `-` in `EnvironmentFile=` makes the defaults file optional. If
  the unit references a packaged defaults file, keep the path consistent.
- Check cross-file consistency before upload:
  - `ExecStart=` matches the symlink target in `debian/*.links` when the
    executable is installed through `.links`.
  - `ReadWritePaths=` and `ReadOnlyPaths=` match directories created by the
    packaging (`debian/*.dirs`, tmpfiles, or `debian/rules`).
  - `EnvironmentFile=` matches the installed `debian/*.default` path.
- See `maintainer-scripts.md` for maintainer script patterns and `qa.md` for
  lintian/autopkgtest validation.
