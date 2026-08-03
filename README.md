# ProveSpec for the desktop

The [ProveSpec](https://provespec.com) workbench as an installable app. Same tool as
[app.provespec.com](https://app.provespec.com), with two differences that matter:

- **It keeps your work.** The browser version holds your products and verdicts in that
  browser's storage. The desktop app keeps them in a database on your machine, so they survive
  a cleared cache and a new laptop.
- **It works offline.** The catalog is fetched once, not on every visit.

This repository is downloads only. Releases are below; there is no source here.

## Install

**Windows** — download `ProveSpec Setup <version>.exe` from
[Releases](https://github.com/provespec/desktop/releases/latest) and run it. Installs for the
current user, so there is no administrator prompt.

Windows will show a blue "Windows protected your PC" screen the first time. The installer is
not code-signed yet: SmartScreen shows that warning for any installer it has not seen enough
copies of, signed or not, and a certificate is what shortens it. Choose **More info** →
**Run anyway**. If you would rather not, [app.provespec.com](https://app.provespec.com) is the
same workbench and needs no install.

**macOS and Linux** — not built yet. The packaging covers them; nobody has produced or tested
a build. Open an issue if you want one.

## What it is for

You have a specification — a written claim about what a product does — and an implementation.
The workbench puts them side by side as a capability tree and tells you what fraction of the
spec actually exists. Specifications come from the
[public catalog](https://provespec.com/catalog/), which is free to read and free to build
against.

## Verifying a download

Every release lists a SHA-256 next to the installer. On Windows:

```powershell
Get-FileHash "ProveSpec Setup 0.6.0.exe" -Algorithm SHA256
```

## Licence

The catalog's specifications are CC BY 4.0. The application is not open source.
