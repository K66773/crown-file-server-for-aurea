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
<name>` removes it, and `crown -I <name>` on an installed package updates it
when the index lists a newer version. I have run that path, including the
update from `aurea-web` 0.1.1 to 0.1.2, in QEMU with AureaOS 0.2.13, not on
real hardware yet. On 0.2.12 and older, `crown -I` can answer "failed (4)"
while the system volume is busy; repeat the command, or update to 0.2.13.

`aurea-web` is an early version of my own browser, currently 0.1.3. It needs
AureaOS 0.2.11 or newer; older systems refuse it. Arabic, Hebrew, Indic and
Thai text is shaped correctly, right-to-left text reads in the right order,
and emoji appear in colour. Some scripts need fonts that arrive with a later
system update. Since 0.1.3, pages you visit again load from a local cache,
and web workers and form checks work. The licence texts of the third-party parts it
contains are in `AureaWeb-LICENSES.txt` next to the package.

Every package lists its licence in the index. Third-party components are
only published when their licence allows redistribution.
