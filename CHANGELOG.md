# Changelog

Contract-relevant changes to the Snowman engine. Body repos should read this
before updating their `snowman` flake input.

## Unreleased (branch: fable)

### Fixed
- **Template:** `template/home/overrides/dev-dotfiles.nix` defined
  `home.activation.dotfilesSync` twice in one attrset, which is a Nix parse
  error. Freshly created body repos were broken as soon as the home overrides
  were imported.
- **`snowman` CLI:** the default flake path written to `/etc/snowman/flake`
  used to be the engine repo's own store path — a flake with no
  `nixosConfigurations`, so every command failed unless `SNOWMAN_FLAKE` was
  exported. The CLI now requires an explicit source: set the new
  `snowman.flakePath` option in your body config (recommended) or export
  `SNOWMAN_FLAKE`.

### Added
- **`snowman deploy <host> [--target user@addr]`** (NixOS only): builds
  another host's config on this machine and switches it over SSH
  (`nixos-rebuild switch --target-host … --sudo --ask-sudo-password`). The SSH
  target defaults to the host name. Building stays local on purpose, so weak
  targets never compile. Refuses to deploy to the current host.
- **linkMap source verification**: a `roles.dotfiles.linkMap` entry whose source
  path does not exist used to produce a symlink pointing at nothing, with no
  warning at build or activation time. Pinned prod mode now checks every source
  at eval and fails the build with the offending paths listed. Dev and git mode
  check at activation instead (`home.activation.dotfilesLinkMapVerify`), because
  pure eval cannot see paths under `$HOME`. The check is a separate activation
  entry, so body repos that replace `home.activation.dotfilesSync` still get it.
  **Upgrade impact:** a body repo carrying stale linkMap entries will fail to
  build or activate until they are fixed or removed. Note that gitignored and
  untracked paths can never satisfy the prod-mode check, because a `github:`
  flake input only carries tracked files.
- **`snowman.flakePath` option** (string): path to the body flake the
  `snowman` CLI operates on. Written to `/etc/snowman/flake`.
- **`snowman secrets ...` subcommand**: delegates to
  `<flake>/bin/snowman-secrets-doctor` in the body repo when present.
- **Host-scoped role schema** (dual-read migration):
  - New: `hosts.<h>.roles.<user> = [ "role" ... ]` binds roles per host;
    `users.<u>.roleConfig.<role> = { ... }` carries per-role settings.
  - Legacy `users.<u>.roles.<r>.enable` + `hosts.<h>.availableRoles` still
    works. When a host defines the new `roles` attribute, the new schema wins;
    if legacy fields are also present, an assertion requires both schemas to
    resolve identically (guards half-finished migrations).
  - Resolution logic lives in `lib/roles.nix` and is exported as
    `snowman.lib.roles` from the flake so body flakes can reuse it for
    standalone `homeConfigurations` instead of duplicating the filter.
  - The resolved role names are exposed (internal) as
    `config.snowman.resolvedRoles.<user>` for migration diffing.
- **Secrets mode observability**: every activation writes
  `/var/lib/snowman/secrets-state.json` (host, usb-bootstrap vs
  rotated-host-key mode) and the USB key import logs its decisions to
  `/var/lib/snowman/usb-import.log`.

### Changed
- **Wi-Fi secrets are now scoped per host**: `wifi-<net>-password` sops
  secrets are only provisioned for networks listed in `hosts.<h>.wifi.networks`
  instead of for every network in the inventory. Hosts without Wi-Fi no longer
  need to be able to decrypt `networks/secrets.yml`.
