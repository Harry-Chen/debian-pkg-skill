# Maintainer Scripts

Maintainer scripts must be idempotent, work under `dash`, and leave debhelper
to handle service and package-manager integration.

All scripts should:

- use `#!/bin/sh`, not bash
- enable `set -e`
- include the `#DEBHELPER#` token where debhelper can inject snippets
- end with `exit 0`

Replace `__PKG__` with the package/service name and adjust paths and users to
the package's actual layout.

## postinst pattern

```sh
#!/bin/sh
set -e
case "$1" in
  configure)
    if ! getent passwd __PKG__ >/dev/null 2>&1; then
      adduser --system --group --no-create-home \
        --home /nonexistent --shell /usr/sbin/nologin __PKG__
    fi
    ;;
esac
#DEBHELPER#
exit 0
```

## prerm pattern

```sh
#!/bin/sh
set -e
#DEBHELPER#
exit 0
```

Do not manually stop services — `dh_installsystemd` handles stopping and
restarting them through the snippet injected at `#DEBHELPER#`.

## postrm pattern

```sh
#!/bin/sh
set -e
case "$1" in
  purge)
    deluser --system __PKG__ || true
    rm -rf /var/lib/__PKG__ /var/log/__PKG__
    ;;
esac
#DEBHELPER#
exit 0
```

Validate install, upgrade, and purge behaviour with `piuparts` where
available; see `qa.md` (*piuparts*).
