# Agent instructions

## Purpose

This repository is a minimal template for Aseprite extensions.
It provides a starting extension, metadata, and a packaging script.
Template users adapt it to their own extensions.
Keep changes useful to a broad range of template users.

## Layout

- `src/init.lua` is the example extension entry point.
- `package.json` supplies extension metadata and contribution paths.
- `default-keys.aseprite-keys` supplies an optional keybinding file.
- `build.py` packages the extension.
- `build/` holds generated packages.
- `.vscode/tasks.json` defines the default VS Code build task.
- `.github/build.yml` contains the supplied release workflow.

The workflow file is currently outside GitHub's workflow directory.
Template users must place it at `.github/workflows/build.yml`
for GitHub to recognize it.
Do not move it without an explicit instruction.

## Building and checking

Use Python 3.6 or newer:

```sh
python build.py
```

The script reads the name and version from `package.json` and writes
`build/{name}-v{version}.aseprite-extension`.
It includes direct entries in `src/`, plus `package.json` and the keys
file when present; it does not collect nested directory contents.
The archive puts source entries at its root.

Running `build.py` is inexpensive and may be used to verify packaging.
Read build and test commands before running them; avoid expensive builds
unless they are needed and authorized.
There is no test suite in this repository.
To check extension behavior, install the built package in Aseprite and
try the changed functionality there.
Report checks actually performed and any gaps.

## Conventions

Keep the template minimal and generic.
Do not add project-specific functionality or assumptions.
Keep metadata, paths, build behavior, and documentation consistent.
Preserve the simple packaging process unless a change requires otherwise.
Document any limitations that affect template users.
Avoid adding dependencies without a clear need.

## Release workflow

The supplied workflow listens for pushes to `main` and manual dispatch.
Its build job checks for `[release]` in the head commit message.
When the job runs, it builds an artifact and creates a GitHub release
using the version from `package.json` as the tag.
Agents must never push, create tags, or write the `[release]` marker
without the owner's explicit instruction.

## Documentation index

- [README.md](README.md): setup, packaging, installation, and releases.
- [LICENSE](LICENSE): license terms for this template.
