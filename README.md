# Crown File Server for Aurea

Package source for **Crown**, the command-line package installer of
[AureaOS](https://github.com/K66773/AureaOS).

Crown installs Aurea packages, libraries and runtime components (for example
the Linux and Windows NT runtimes or a Python runtime) on an existing Aurea
base system, so the base system stays small and everything else stays
optional.

## Layout

- `index.json` lists every package: name, category, version, size, SHA-256
  of the download and the release asset it comes from.
- Package files are attached to the GitHub releases of this repository.
- The index will be signed. Crown refuses a package whose hash or index
  signature does not match.

## Status

The index is signed (RSA-3072, SHA-256) and lists six packages. `crown -L`
shows them, `crown -I <name>` downloads, checks and installs one, `crown -R
<name>` removes it. I have run that path in QEMU with AureaOS 0.2.11, not on
real hardware yet.

`aurea-web` is an early version of my own browser. It needs AureaOS 0.2.11 or
newer; older systems refuse it. The licence texts of the third-party parts it
contains are in `AureaWeb-LICENSES.txt` next to the package.

Every package lists its licence in the index. Third-party components are
only published when their licence allows redistribution.
