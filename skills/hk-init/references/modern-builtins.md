# Modern hk builtin subset

Curated from `hk builtins` (hk 2.16.0). The picks below favour fast,
single-binary, mostly Rust/Go tools over the older Node/Python-runtime linters they
replace. Builtin names are the snake_case Pkl identifiers (`Builtins.ox_lint`).

Once the steps are chosen, see `pipeline.md` for the order to run them in.

## Always on

| Builtin                                                                              | Tool needed                       |
| ------------------------------------------------------------------------------------ | --------------------------------- |
| `check_conventional_commit` (in `commit-msg`)                                        | — (uses `hk util`, no extra tool) |
| `check_merge_conflict`, `trailing_whitespace`, `newlines`, `check_added_large_files` | — (built into hk)                 |
| `gitleaks`, `detect_private_key`                                                     | `gitleaks`                        |
| `typos` — spell check across all text; replaces codespell/cspell                     | `typos`                           |
| `hk_validate` — runs `hk validate --deny-warnings` when `hk.pkl` changes             | — (uses `hk`)                     |

## By evidence in the repo

| Evidence in repo                       | Modern step(s)                                                                | Replaces                             | mise tool                                                |
| -------------------------------------- | ----------------------------------------------------------------------------- | ------------------------------------ | -------------------------------------------------------- |
| `*.ts`/`*.js`, `package.json`          | `ox_lint`, `oxfmt`                                                            | `eslint`, `prettier`                 | `oxlint`, `npm:oxfmt`                                    |
| `tsconfig.json`                        | `tsc`                                                                         | —                                    | project-local via `package.json`                         |
| pnpm/npm workspaces monorepo           | `sherif`, optionally `knip`                                                   | —                                    | `npm:sherif`, `npm:knip`                                 |
| `bunfig.toml`, `bun.lock`              | `bun_fmt`, `bun_check`; opt-in `bun_test`                                     | `oxfmt`, `tsc` in Bun-only repos     | `bun`                                                    |
| `*.py`, `pyproject.toml`               | `ruff`, `ruff_format`                                                         | `black`, `flake8`, `isort`, `pylint` | `ruff`                                                   |
| Python with type annotations           | `ty`                                                                          | `mypy`                               | `ty`                                                     |
| `pyrefly.toml` or `[tool.pyrefly]`     | `pyrefly` instead of `ty`                                                     | `mypy`                               | `pipx:pyrefly` (1.5.0+)                                  |
| `[tool.zuban]`                         | `zuban` instead of `ty`                                                       | `mypy`                               | `pipx:zuban`                                             |
| `pyrightconfig.json`, `[tool.pyright]` | `pyright` (existing config wins)                                              | —                                    | `npm:pyright`                                            |
| `[tool.bandit]` or `.bandit`           | `bandit`                                                                      | —                                    | `pipx:bandit`                                            |
| Dependency lockfiles                   | `osv_scanner` (opt-in, see notes)                                             | —                                    | `osv-scanner`                                            |
| `*.md`                                 | `rumdl`, `rumdl_format`                                                       | `markdown_lint` (markdownlint-cli2)  | `rumdl`                                                  |
| `*.yaml`/`*.yml` (beyond a couple)     | `ryl`, `ryl_format`                                                           | `yamllint`, `yamlfmt`, `prettier`    | `aqua:owenlamont/ryl` (0.22+)                            |
| YAML embedded in markdown              | `ryl_markdown`, `ryl_markdown_format`                                         | —                                    | `aqua:owenlamont/ryl`                                    |
| `*.toml`                               | `tombi`, `tombi_format`                                                       | `taplo`, `taplo_format`              | `tombi`                                                  |
| `Cargo.toml`                           | `cargo_fmt`, `cargo_clippy`; opt-in `cargo_test`                              | —                                    | — (rustup toolchain)                                     |
| `go.mod`                               | `golangci_lint`, `go_fumpt`                                                   | `go_fmt`, `go_vet`, `staticcheck`    | `golangci-lint`, `gofumpt`                               |
| `*.sh`, shebang scripts                | `shellcheck`, `shfmt`                                                         | —                                    | `shellcheck`, `shfmt`                                    |
| `.github/workflows/`                   | `jactionlint`; `gh_actions_lock` or `pinact`                                  | `actionlint`, `zizmor`               | `jactionlint`, `aqua:github/gh-actions-lock` or `pinact` |
| `Dockerfile*`                          | `hadolint`                                                                    | —                                    | `hadolint`                                               |
| `docker-compose.y*ml`                  | `dclint`                                                                      | —                                    | `npm:dclint`                                             |
| `*.tf`                                 | `tofu` (or `terraform`), `tf_lint`, `tofu_validate` (or `terraform_validate`) | —                                    | `opentofu`/`terraform`, `tflint`                         |
| `*.tf` with `terraform-docs` READMEs   | `terraform_docs`, `terraform_validate`                                        | —                                    | `terraform-docs`, `terraform`                            |
| `terragrunt.hcl`                       | `terragrunt_hcl_fmt`, `terragrunt_hcl_validate`                               | —                                    | `terragrunt` (1.0.8+)                                    |
| Kubernetes manifests                   | `kubeconform`, `kube_linter`                                                  | —                                    | `kubeconform`, `kube-linter`                             |
| `*.lua`                                | `stylua`, `selene`                                                            | `luacheck`                           | `stylua`, `cargo:selene`                                 |
| `*.nix`                                | `nix_fmt` (or `alejandra`), `deadnix`                                         | —                                    | — / `alejandra`, `deadnix`                               |
| `*.pkl` (e.g. `hk.pkl` itself)         | `pkl`, `pkl_format`                                                           | —                                    | `pkl`                                                    |
| `mise.toml`                            | `mise` (`mise fmt`)                                                           | —                                    | — (mise is already required)                             |
| OpenAPI spec files                     | `vacuum`                                                                      | `spectral`                           | `vacuum`                                                 |
| Docs-heavy repo, prose matters         | `harper`                                                                      | `vale`, `textlint`                   | `harper-cli` (source install)                            |
| Many external links in docs            | `lychee`                                                                      | —                                    | `lychee`                                                 |
| `keep-sorted start` markers            | `keep_sorted`                                                                 | —                                    | `aqua:google/keep-sorted`                                |
| `.env`, `.env.*`, `*.env` committed    | `dotenv_linter`                                                               | —                                    | `dotenv-linter`                                          |

### Other languages

Add these only on clear evidence. `hk init` detects most of them.

| Evidence in repo                 | Builtin(s)                     | mise tool                                             |
| -------------------------------- | ------------------------------ | ----------------------------------------------------- |
| `*.typ`                          | `typstyle`, `tinymist`         | `typstyle`, `tinymist` (0.14.20+)                     |
| `.ansible-lint`, playbooks/roles | `ansible_lint`                 | `pipx:ansible-lint`                                   |
| `*.pkr.hcl`                      | `packer_fmt`                   | `packer`                                              |
| `*.proto`                        | `protolint`                    | `protolint`                                           |
| `*.php`                          | `phpstan`                      | project-local via `composer.json`                     |
| `*.html.erb`, `.herb.yml`        | `herb_lint`, `herb_format`     | `npm:@herb-tools/linter`, `npm:@herb-tools/formatter` |
| `*.cs`, `*.csproj`               | `csharpier`, `roslynator`      | `dotnet:csharpier`, `dotnet:roslynator.dotnet.cli`    |
| `*.c`/`*.cpp`/`*.h`              | `clang_format`, `cppcheck`     | `conda:cppcheck`                                      |
| `*.clj`/`*.cljs`/`*.edn`         | `clj_kondo`, `cljstyle`        | `clj-kondo`, `cljstyle`                               |
| `*.kt`, `detekt.yml`             | `detekt`                       | `github:detekt/detekt`                                |
| `Snakefile`, `*.smk`             | `snakefmt`, `snakemake`        | `pipx:snakefmt`, `pipx:snakemake`                     |
| `*.rst`                          | `rstcheck`                     | `pipx:rstcheck`                                       |
| `*.xcodeproj` (macOS only)       | `xcodebuild` with `scheme` set | `xcbeautify`                                          |

## Legacy → modern at a glance

| Legacy builtin                                 | Modern replacement       | Why                                                    |
| ---------------------------------------------- | ------------------------ | ------------------------------------------------------ |
| `eslint`                                       | `ox_lint`                | Rust, ~50-100x faster, no node_modules resolution cost |
| `prettier`                                     | `oxfmt`                  | Prettier-compatible output, Rust, single binary        |
| `black`, `flake8`, `isort`, `pylint`           | `ruff` + `ruff_format`   | One tool covers lint + format + import sort            |
| `mypy`                                         | `ty`                     | Rust, incremental, far faster (still pre-1.0)          |
| `markdown_lint`                                | `rumdl` + `rumdl_format` | Rust, no Node runtime; same rule IDs as markdownlint   |
| `yamllint`                                     | `ryl`                    | Rust re-implementation, reads `.yamllint` config       |
| `yamlfmt`                                      | `ryl_format`             | Same binary as `ryl`, one tool for YAML lint + format  |
| `taplo`, `taplo_format`                        | `tombi`, `tombi_format`  | Schema-aware TOML lint + format                        |
| `go_fmt`, `go_vet`, `staticcheck`, `err_check` | `golangci_lint`          | One meta-linter run instead of N processes             |
| `go_fmt`                                       | `go_fumpt`               | Stricter superset of gofmt                             |
| `luacheck`                                     | `selene`                 | Rust, better diagnostics                               |
| `vale`, `textlint`                             | `harper`                 | Rust, no config or style-package setup                 |
| `actionlint`, `zizmor`                         | `jactionlint`            | Maintained actionlint fork with zizmor's audits, fixes |
| codespell / cspell (external)                  | `typos`                  | Rust, near-zero false positives, autofix               |

## Notes on specific picks

- **`ox_lint` / `oxfmt`** — oxfmt is Prettier-compatible and orders of magnitude faster.
  If the repo already has `biome.json`, keep `biome` instead; it covers both roles.
  If the repo uses vite-plus, `vp_check` / `vp_fmt` / `vp_lint` wrap the same oxc engine
  behind the `vp` CLI.
- **`ty`** is Astral's type checker and is still pre-1.0. Offer it, but fall back to
  `mypy` if the repo has existing mypy config or the check turns out too noisy.
  `pyrefly` and `zuban` are fast alternatives. Select one of them only when the repo
  already configures it. Use one type checker, not several.
- **`rumdl`** ships a linter (`rumdl check`) and a formatter (`rumdl fmt`) as two
  separate builtins. Include both for docs repos, just `rumdl_format` if you only want
  formatting and no rule enforcement.
- **`ryl` / `ryl_format`** are two builtins from one binary: `ryl` lints (and fixes), and
  `ryl_format` formats. Make `ryl_format` depend on `ryl`. The `ryl` builtin runs
  `ryl check`, so it needs ryl 0.22 or later.
- **`betterleaks`** is a faster, more configurable gitleaks alternative that reads
  `.gitleaks.toml`. A reasonable swap, but `gitleaks` stays the default — wider adoption
  and a longer track record. `trufflehog` is another alternative; hk runs it offline
  with `--no-verification`. Use one secret scanner.
- **Secret scan on push.** `(Builtins.gitleaks) { scan = "commits" }` scans every commit
  in the pushed range, not only the changed files. Use it in `pre-push`; see
  `pipeline.md`.
- **`jactionlint`** (`Builtins.jactionlint`, hk 2.6.0+) checks GitHub Actions correctness
  and security, including the checks in `actionlint` and the audits in `zizmor`. In fix
  mode it changes workflow files, so place it with the content fixers. If a YAML
  formatter shares those files, make it depend on the `jactionlint` step.
- **`gh_actions_lock`** checks that `.github/workflows/actions.lock` pins every action.
  The check is offline. The fix calls the GitHub API when pins are missing, with
  `GH_TOKEN`/`GITHUB_TOKEN` when set. Select it when the repo has `actions.lock`.
  Otherwise **`pinact`** pins actions to commit SHAs in the workflow files and can
  update them (`pinact_update`). Use one of the two, not both.
- **`osv_scanner`** queries the OSV database over the network. Suggest it for `pre-push`
  or CI with `cache = true`, not for `pre-commit`.
- **`hk_validate`** fails the hook when `hk.pkl` has warnings. It costs nothing when
  `hk.pkl` did not change, so add it to every repo.
- **`cargo_test`, `bun_test`, `xcodebuild`** run test suites or builds. They are slow, and
  `hk init` does not enable them. Add them only if the user asks, and prefer `pre-push`.
- **`knip`** (unused files/deps/exports) and **`sherif`** (monorepo package.json hygiene)
  are useful but opinionated — they frequently fail on first run in an existing repo.
  Suggest them, don't add them silently.

## Avoid overlapping formatters

`oxfmt`'s default glob covers markdown, YAML, TOML, JSON, CSS, HTML and GraphQL in
addition to JS/TS. Exactly one formatter must own each file type, or the two will fight
on every commit. When combining, narrow `oxfmt` to the types nothing else claims:

```pkl
["oxfmt"] = (Builtins.oxfmt) {
    glob = List("**/*.js", "**/*.mjs", "**/*.cjs", "**/*.ts", "**/*.mts", "**/*.cts",
                "**/*.jsx", "**/*.tsx", "**/*.json", "**/*.jsonc", "**/*.css", "**/*.html")
}
```

Ownership precedence when both are selected: `rumdl_format` > oxfmt for markdown,
`tombi_format` > oxfmt for TOML, `ryl` / `yamlfmt` > oxfmt for YAML.

In a repo with **no** JS/TS at all, the inverse is fine — a single `oxfmt` step can cover
markdown/JSON/YAML without pulling in three more tools.

## mise install lines

Since hk 2.15.0, `hk init --mise` writes each selected builtin's tool into `mise.toml`
at `latest`, and keeps tools that are already there. When you write `mise.toml` by hand,
use the names below. Each builtin's page on <https://hk.jdx.dev/builtins> has an
**Install** line with the exact name.

Most of the subset is a plain registry name:

```toml
[tools]
oxlint = "latest"
oxfmt = "latest"
rumdl = "latest"
tombi = "latest"
ty = "latest"
typos = "latest"
gitleaks = "latest"
jactionlint = "latest"
pinact = "latest"
sherif = "latest" # JS monorepo linter
osv-scanner = "latest"
vacuum = "latest"
```

These are not in the mise registry and need an explicit backend:

```toml
[tools]
"aqua:owenlamont/ryl" = "latest" # yamllint in Rust, plus a formatter
"aqua:Kampfkarren/selene/light" = "latest" # Lua linter
"aqua:github/gh-actions-lock" = "latest"
"aqua:google/keep-sorted" = "latest"
"pipx:pyrefly" = "latest"
"pipx:zuban" = "latest"
"pipx:bandit" = "latest"
"npm:knip" = "latest"
"npm:dclint" = "latest" # docker compose linter
```

`harper` needs the `harper-cli` binary, which is published to neither crates.io nor the
mise registry — it has to come from source
(`cargo install --git https://github.com/automattic/harper harper-cli`). Only add the
`harper` step if the user explicitly wants prose linting and accepts that install path.

Always verify a tool resolves before writing its step into `hk.pkl`:
`mise x -- <tool> --version`.
