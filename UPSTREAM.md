# Tracking upstream VODKA

PascalVODKA is based on **VODKA v0.7.6** (merged on `cursor/upstream-v076-merge-d382`, atop the v0.7.5 work in `cursor/upstream-v075-merge-2834` / PR #1; prior base `ad61e457` for v0.7.0). The repository keeps upstream's
full history, so new upstream commits merge normally.

## Remotes

| Remote | Repository | Use |
|---|---|---|
| `origin` | [CheatoOfficial/pascalvodka](https://github.com/CheatoOfficial/pascalvodka) | this fork; push here |
| `upstream` | [skuza-oss/vodka](https://github.com/skuza-oss/vodka) | read-only; fetch and merge |
| `larp` | local `E:\up-main` | the larp tree used for reference builds |

## Branches

- **`main`** — PascalVODKA: upstream plus the GTX 10 port and fixes. Pushes go to `origin/main`.
- **`vodka-main`** — pristine mirror of `upstream/main`. Never commit on it; use it to diff or reset.

## Check for a new upstream

```powershell
git fetch upstream --tags
git log --oneline main..upstream/main
gh release list -R skuza-oss/vodka
```

A scheduled workflow (`.github/workflows/upstream-watch.yml`) also runs every Monday and opens an
issue titled `Upstream VODKA vX.Y.Z is out` when a tag newer than the version in
`launcher/src-tauri/Cargo.toml` appears. Run it on demand from **Actions → upstream-watch → Run workflow**.

## Merge a new upstream release

```powershell
git switch main
git fetch upstream --tags
git merge upstream/main
```

Conflict hotspots (our additions, not upstream's):

| File | What lives there |
|---|---|
| `crates/larp-gpu/src/draw.rs` | meshemu hooks, ambient stand-in, shadow skip |
| `crates/larp-gpu/src/host.rs` | hitch logger, `LARP_AGILITY` runtime choice, present path |
| `crates/larp-gpu/src/pipeline/make.rs` | async mesh, `LARP_LEAVE_OUT`, GTX 10 hang skips |
| `crates/larp-gpu/src/dlssfg.rs` | MVFG generator, `LARP_FG_TURN_RESET` |
| `crates/larp-gpu/src/meshemu.rs` | the mesh-shader emulation itself |
| `apps/larp/src/agility.rs` | Windows D3D12 vs Agility SDK selection |
| `launcher/src-tauri/src/updater.rs` | update source points at this repository |
| `launcher/src` | English-only UI |

Rules of thumb:

1. Take upstream's side for VODKA's own code unless the hunk is one of ours above.
2. Re-apply our call sites by hand inside upstream's functions, not the other way round.
3. Keep `LARP_*` switch names stable: users' `Run-Tuned.cmd` depends on them.

## After merging

1. `cargo check --release -p larp` (a full `scripts/build-release.ps1` also works).
2. Bump the version in **all four** places together; the release script refuses a mismatch:
   - `launcher/src-tauri/Cargo.toml`
   - `launcher/src-tauri/tauri.conf.json`
   - `launcher/package.json`
   - `CHANGELOG.md` (`## x.y.z` heading)
3. Build, test on the GTX 1080 Ti, and update the measured table in `README.md` if the numbers move.

## About the GitHub fork badge

GitHub cannot mark an existing repository as a fork. Tracking is done with the `upstream` remote,
the `vodka-main` branch and the watcher issue. A true fork network entry would require creating the
fork on GitHub first and pushing this history into it.
