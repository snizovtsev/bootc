# NAME

bootc-setup-root-conf.toml

# SYNOPSIS

`/usr/lib/composefs/setup-root-conf.toml`

# DESCRIPTION

When the composefs backend is active, `bootc-root-setup.service` runs in the
initramfs to mount the root filesystem before switch-root.  It reads this
optional TOML configuration file to control how `/`, `/etc`, and `/var` are
mounted.

If the file does not exist all options take their documented defaults.

The presence of this file (even if empty) also marks the image as
composefs-native, which decides the storage backend `bootc install` uses:
if the image also has no ostree `prepare-root.conf`, it is installed with
the composefs backend, and otherwise with ostree (see
[bootc-installation(7)](../bootc-installation.7.md)). `bootc container lint`
then also no longer requires the `/ostree` symlink or the ostree
`prepare-root.conf` composefs configuration used by the ostree backend.

The `51bootc` dracut module installs this file into the initramfs automatically
when it is present on the host image.  Image authors can therefore ship the
file at this path in their container image and rebuild the initramfs with a
plain `dracut --force`; no `--include` flags are needed.

# SECTIONS

## `[root]`

The root filesystem is read-only by default. The `mount` setting controls
the image filesystem, including `/usr`, `/opt`, `/srv` and any other paths
without a separate mount.

- `none` (default) keeps the composefs image read-only.
- `overlay` makes the root writable. Composefs stores changes in
  `/sysroot/state/deploy/<digest>/root/upper` and uses the adjacent `work`
  directory. Rebooting the same deployment preserves those changes.
  A new deployment starts with a clean upper directory. Rolling back
  restores the previous deployment's changes until garbage collection
  removes that deployment.
- `transient` adds a tmpfs layer. Changes disappear at reboot.

The legacy `transient = true` setting selects `mount = "transient"` when
`mount` is absent. A writable root allows local changes to override files
from the verified image.

By default, `/etc` and `/var` have separate mounts. Each deployment has its
own `/etc` and bootc merges local changes forward during upgrades. All
deployments share `/var`. A symlink into `/var` follows that shared lifetime.

## `[etc]`

Controls how `/etc` is mounted from the deployment state directory.

`mount` (string)
  One of `"none"`, `"bind"` (default), `"overlay"`, or `"transient"`.

  - `none` (alias `"root"`) leaves `/etc` on the root filesystem. Its
    writability and lifetime follow the root mount. With a read-only root,
    provide required configuration in the image or through other mounts.
  - `bind` — `/etc` is bind-mounted from the deployment state directory,
    preserving persistent per-machine changes across reboots (the default
    ostree behaviour).
  - `overlay` — `/etc` is an overlayfs with the deployment state as the upper
    layer; writes go to state and persist across reboots.
  - `transient` — `/etc` is a tmpfs overlay; all runtime edits are discarded
    on reboot.  Suitable for immutable or sealed images where `/etc` drift
    is undesirable.

`transient` (boolean, default: `false`)
  Shorthand for `mount = "transient"`.  Ignored when `mount` is also set.

## `[var]`

Controls how `/var` is mounted from the deployment state directory.

`mount` (string)
  One of `"bind"` (default) or `"none"`.

  - `bind` — `/var` is bind-mounted from the deployment state directory,
    preserving persistent per-machine data across reboots (the default).
  - `none` (alias `"root"`) — `/var` is not remounted; the composefs image's
    empty `/var` directory is used.  Combine with `systemd.volatile=state`
    (see below) to get a fresh tmpfs on every boot.

For a fresh, ephemeral `/var` on every boot (e.g. for stateless or kiosk
systems), use the `systemd.volatile=state` kernel argument.  `bootc-root-setup`
detects this karg automatically and skips the `/var` bind-mount, so no
explicit `[var]` section is needed.  The karg can be baked into the image via
`/usr/lib/bootc/kargs.d/`:

```toml
# /usr/lib/bootc/kargs.d/50-var-volatile.toml
kargs = ["systemd.volatile=state"]
```

This causes systemd to mount `/var` as a plain tmpfs at early boot, which is
fully compatible with tools like podman that use overlayfs under `/var`.
Note: unlike `/etc` and `/root`, using overlayfs (the `"transient"` mount type
from earlier releases) for `/var` is not supported because it breaks podman and
other tools that use overlayfs under `/var/lib/containers`.

# EXAMPLES

A writable root scoped to each deployment, with the default separate
`/etc` and `/var` mounts:

```toml
[root]
mount = "overlay"
```

Default read-only root with persistent configuration:

```toml
[etc]
mount = "bind"
```

Transient `/etc` — suitable for sealed or integrity-verified images where
runtime `/etc` changes should be discarded on reboot:

```toml
[etc]
transient = true
```

Transient root with read-only `/etc` — `/` and `/etc` follow the composefs
image exactly within the session (all writes discarded on reboot).  To also
make `/var` ephemeral, combine with `systemd.volatile=state` in kargs.d:

```toml
[root]
transient = true

[etc]
mount = "root"
```

# FILES

`/usr/lib/composefs/setup-root-conf.toml`
  The configuration file read by `bootc-root-setup.service`.

# SEE ALSO

**bootc-root-setup.service(5)**, **bootc(8)**

# VERSION

<!-- VERSION PLACEHOLDER -->
