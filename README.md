# nnpurge

Free disk space by clearing Xcode build data and Swift Package Manager caches

nnpurge is a command-line tool for macOS developers. Choose what to remove interactively, or use flags to target all build data, Git worktree build data, stale package caches, or a project's cached dependencies. Cleanup reports the space freed and any items that could not be deleted.

This repository holds release builds, not source code.

## Install

Requires macOS 15 or later and Homebrew.

```sh
brew install nikolainobadi/nn/nnpurge
```

## Clean up Xcode build data

Cleanup permanently deletes the selected folders rather than moving them to the Trash. Close Xcode before cleaning up; if it is running, nnpurge asks whether to proceed, wait, or cancel. Both cleanup commands ask for confirmation before deleting.

```sh
nnpurge derived-data
```

Choose all Derived Data, individual folders, or folders built from Git worktrees. Folders are shown with their sizes, largest first. nnpurge uses Xcode's configured Derived Data location, which defaults to `~/Library/Developer/Xcode/DerivedData`.

To skip the selection step:

```sh
nnpurge derived-data --all
```

Use `--worktrees` instead of `--all` to target only folders built from Git worktrees. Add `--skip-size` to start faster without measuring sizes or reporting freed space. `--all` and `--worktrees` cannot be combined.

## Clean up Swift Package Manager caches

```sh
nnpurge package-cache delete
```

Choose all cached repositories, individual packages, stale packages, or packages used by the project in the current directory. These are the shared repository caches in `~/Library/Caches/org.swift.swiftpm/repositories`. SwiftPM downloads deleted packages again the next time they are resolved.

Use one of these flags to skip the selection step:

| Flag | What it selects |
| --- | --- |
| `--all` | Every cached package repository |
| `--stale` | Packages not fetched in the last 30 days, including those with no fetch date |
| `--project` | Cached packages matching the current project's `Package.resolved` |

For example:

```sh
nnpurge package-cache delete --stale
```

Run `--project` from the project directory after resolving its dependencies. nnpurge looks for `Package.resolved` in that directory and in its Xcode workspace or project. Pass only one selection flag at a time.

Selection flags still require deletion confirmation. Add `--yes` to accept that confirmation. `--ignore-xcode` also skips the running-Xcode question and proceeds even if Xcode is open.

## Configure the Derived Data location

Show the location nnpurge reads from Xcode:

```sh
nnpurge config show
```

Quit Xcode before changing its setting. To choose a dedicated folder:

```sh
nnpurge config set-derived-data-path "$HOME/Developer/XcodeDerivedData"
```

This changes Xcode's setting under Settings > Locations. It does not move or delete existing Derived Data; Xcode creates the new folder on its next build. Root, home, and ancestor directories of the home folder are rejected as cleanup locations.

To restore Xcode's default location:

```sh
nnpurge config reset-derived-data-path
```

## Help

```sh
nnpurge --help
nnpurge derived-data --help
nnpurge package-cache delete --help
```

## Releases

Builds and release notes for every version are on the [releases page](https://github.com/nikolainobadi/nnpurge-releases/releases).
