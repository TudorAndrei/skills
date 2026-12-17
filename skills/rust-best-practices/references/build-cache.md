# Shared Build Cache: mr boxington (mbx)

Sources:

- https://mr-boxington.jdx.dev/
- https://jdx.dev/posts/2026-09-05-introducing-mr-boxington/ (current as of mbx 1.21)

mbx is a machine-wide, self-pruning build cache for Cargo. Cargo still resolves dependencies and plans the build. mbx wraps the compiler calls: it restores known outputs and compiles only unknown units. It keys outputs by their inputs and replaces checkout-specific paths with portable placeholders, so one cache serves many projects, git worktrees, and CI runs. A cache agent starts with each build command and stops with it; there is no persistent daemon. Standard Cargo commands (`cargo build`, `test`, `clippy`) continue to work.

Use it when the user builds the same dependencies in many worktrees or checkouts, when `target/` directories fill the disk, when parallel Cargo commands (for example, several agents in worktrees) compete for CPU and memory, or when CI rebuilds from zero on each run.

## Install

With mise (needs mise 2026.9.2 or later; omit `--global` for a project-scoped setup):

```sh
mise use --global --tool-option mr_boxington=true rust mr-boxington
```

Or commit the setting to `mise.toml`:

```toml
[tools]
rust = { version = "stable", mr_boxington = true }
mr-boxington = "latest"
```

Without mise:

```sh
cargo install mbx --locked
mbx setup          # installs a Cargo shim and configures rust-analyzer
mbx setup --status # shows the current setup
```

Editors, SSH sessions, and agents that do not activate mise must run `mise exec -- cargo build`, or have the mise shims on `PATH`.

No config file is necessary. See https://mr-boxington.jdx.dev/guide for the configuration reference.

## Verify

From the workspace root:

```sh
mbx doctor
mbx build
```

The first build fills the cache. To show reuse, build into two fresh target directories with the same command and options, then run:

```sh
mbx explain --last # where misses began and which key inputs differed
mbx cache stats    # store, target, and incremental sizes
```

## Commands

| Command                         | Purpose                                                           |
| ------------------------------- | ----------------------------------------------------------------- |
| `mbx build` / `test` / `clippy` | Run Cargo through mbx without the shim                            |
| `mbx adopt --recursive ~/src`   | Put existing `target/` directories under mbx management           |
| `mbx gc [--dry-run]`            | Run or preview collection                                         |
| `mbx explain --last`            | Show where cache misses began and which inputs differed           |
| `mbx analyze`                   | Split uncached compiler time by cause, and show the critical path |
| `mbx stats`                     | Show lifetime savings (time, bytes pruned, bytes deduplicated)    |
| `mbx tui`                       | Show the live scheduler and the Insights screen                   |
| `mbx exec`                      | Cache make or CMake builds through compiler launchers             |
| `mbx settings set …`            | Change the global config                                          |

To turn off the terminal progress display, set `CARGO_TERM_PROGRESS_WHEN=never`. CI and redirected output keep the normal Cargo output plus a one-line summary.

## Storage

The real target directory is under the mbx cache root, and the checkout gets a `target` symlink. CI builds do not change `target/`. `mbx adopt` keeps the contents of an existing `target/`.

Defaults:

- mbx removes target directories whose checkout no longer exists, or that were not used for 30 days.
- Background GC runs one time per hour at most. When the disk is low, GC runs every five minutes and removes incremental state and least recently used targets first.
- With Cargo 1.100 or later, mbx prunes build units that a live target did not use for a month, and a new worktree copies registry and git dependency units from existing checkouts.

Useful settings:

- `target.keep`: checkouts that mbx never collects for age or size.
- `target.evict_first`: checkouts that mbx removes first, for example `.claude/worktrees`.
- `gc.max_total_size`: one overall size limit.
- `scheduler.tests = true`: run test binaries through the shared permit pool.
- `eager_incremental`: opt-in seeding of incremental state.

Restored files use reflinks (APFS, btrfs, XFS, ReFS) where possible, then read-only hard links (for example on ext4), and copies as the last option. Disk-usage tools show the full size of reflinked and hard-linked files, so the sum of the cache and all `target/` directories is too high. Copies use real disk space.

## Parallel builds and memory

- When two builds start the same cold compile at the same time, mbx compiles it one time and the other build waits for the result.
- `check` and `clippy` write to their own subdirectory, so they can run at the same time as `build`.
- Two builds, or a build and a test run, still need separate targets (for example `CARGO_TARGET_DIR=target/tests`).
- All concurrent Cargo commands share one memory budget: 85% of physical memory, or the container limit. Under live memory pressure (PSI on Linux, available memory on macOS), mbx stops new compiler starts and continues after five healthy seconds. It does not stop running compilers.

## Limitations

- When mbx cannot describe the inputs precisely, it runs the compiler normally and does not cache the output.
- Build scripts that put the checkout path into their output do not get cache hits across checkouts.
- Crates that you edit frequently keep private incremental state outside the shared cache.
- A cold build still compiles everything, and tracking adds overhead. The gain comes from reuse after branch changes and in new worktrees.
- A different compiler, feature set, or other input gives a different key.
- Memory estimates can be wrong for crates that mbx has not seen. A single compilation larger than the available RAM still fails.

## GitHub Actions

```yaml
permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: jdx/mr-boxington-action@v1
      - run: mbx test --workspace
```

- The action restores a pruned target directory and the registry (as rust-cache does), and runs builds through mbx.
- Pushes to the default branch save a new cache entry. Pull requests only restore it, unless you opt in. Pull requests from forks always only restore. Pull requests never publish to a remote backend.
- The `objects` mode exports only the cache entries that the job used or made.
- If the project pins a toolchain, install it before the action and pass it through the action's `toolchain` input.
- For parallel steps (for example `mbx clippy` and `mbx test`), give each step its own `CARGO_TARGET_DIR`.
- For a remote cache, set `backend: remote` with `remote-url` and `namespace` (self-hosted cache server), or an S3-compatible bucket URL (S3, R2, MinIO) with credentials from `aws-actions/configure-aws-credentials` (OIDC). On EC2 with an instance role, `s3://` needs no credentials.
- Local development gets the largest gain. Measure the full CI workflow before and after you change from another cache layer.

Details: https://mr-boxington.jdx.dev/github-action
