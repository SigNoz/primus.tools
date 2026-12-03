---
name: tool-creator
description: >-
  Create a new tool in primus.tools following the repo's standard layout, or bring an existing tool into it. Tools live at the repo root as `<tool>/` (Go today; JS and Python later). Use when adding a tool, moving one over from primus, reviewing a tool's structure, or when the user says "new tool", "scaffold a tool" or "restructure this tool".
---

# Create a tool in primus.tools

primus.tools holds the source and releases of the CLIs that primus make targets run. A tool is a standalone binary: make passes it arguments and checks its exit code. There is no plugin system, protocol or manifest.

Before writing code, agree the tool's name, subcommands and flags with the user, and offer options. Make the smallest tool that does the job: no speculative modes, flags or abstractions.

## The tool contract (every language)

- **Location:** one folder per tool at the repo root, `<tool>/`, with no language prefix. CI and release read the language from the folder's files (`go.mod`, `package.json`, `pyproject.toml`). A tool can't be named after an existing root entry (`.github`, `.agents`, `README.md`, ...).
- **Tags:** `<tool>/vX.Y.Z`. Stay below v2: a Go v2 changes the module path and every import, and breaking CLI changes are absorbed by bumping the pin in primus (`<TOOL>_VERSION`).
- **Release assets:** `<tool>-<os>-<arch>` for os in {linux, darwin} and arch in {amd64, arm64}, static (`CGO_ENABLED=0`), plus a `checksums.txt` (`sha256sum`) that primus verifies after downloading.
- **I/O:** stdout carries only the payload, which make or a pipe consumes. Logs and errors go to stderr. With no path arguments, read stdin.
- **Exit codes:** 0 on success, 1 on any error. A check that finds problems (for example "would reformat") is an error.
- **Settings:** positional arguments are what the tool works on; flags say how. Every flag has a `<TOOL>_<FLAG>` env twin (dashes become underscores; `--log-level` on `kyaml` is `KYAML_LOG_LEVEL`). Precedence: flag, then env, then default. An empty variable counts as unset.
- **No baked-in defaults** for a repo, pod or tenant. Those come from flags or input files at runtime.
- **Secrets** are ordinary flags (`--github-token`) that callers set only through the env twin (`KYAML_GITHUB_TOKEN`), never on the command line. See [Secrets](#secrets).
- **Self-contained:** tools never import each other. Shared code (errors, the env bridge) comes from `github.com/SigNoz/baseplate.go`; if something general is missing, add it there and tag it, don't copy it between tools.

## Go layout

```
<tool>/
├── go.mod          # module github.com/SigNoz/primus.tools/<tool>
├── go.sum
├── Makefile        # help + checks through primus
├── README.md       # usage, subcommands, flags with env twins, exit codes, development
├── main.go         # calls cmd.Execute and exits 1 on error; nothing else
├── cmd/            # the cobra layer: the only package that imports cobra
│   ├── root.go             # newRootCmd, PersistentPreRunE (cobraenv.Parse), Execute, version
│   ├── config.go           # config chunks shared by several commands
│   ├── <group>.go          # a group command's constructor only
│   └── <group>_<action>.go # one subcommand (<action>.go for a flat tool)
├── internal/       # all logic; its structure is up to the tool
├── testdata/       # fixtures, for tools that process files
└── hack/<name>/    # dev-only programs (generators), each with its own go.mod
```

Templates for `main.go`, `cmd/root.go`, a subcommand, a config chunk, `go.mod`, the `Makefile` and the README are in [references/go.md](references/go.md).

## Creating a Go tool

1. Agree the name, subcommands and flags with the user. Name the binary after the tool in full.
2. Create `<tool>/` from the templates. `go mod init github.com/SigNoz/primus.tools/<tool>`, with the capitalized org.
3. Require the latest tagged baseplate.go (`go get github.com/SigNoz/baseplate.go@latest`). Never use `replace` or a committed `go.work`; if baseplate.go needs a change, land and tag it there first.
4. Use the newest `go` directive and keep every tool on the same one.
5. Write the logic in `internal/`, the cobra wiring in `cmd/`.
6. Run the checks (below) and fix everything they report.
7. Write the README.

When moving a tool from primus (`src/go/<tool>`), change its module path to `github.com/SigNoz/primus.tools/<tool>`, replace any `os.Getenv` defaults with the env bridge, and replace stdlib errors with baseplate.go errors.

## Go conventions

These come from theia-factory, notifier and signoz-operator. Where they disagree, theia-factory wins. When unsure, read those repos before inventing a pattern.

### Commands

- Every command comes from a constructor (`newRootCmd`, `newFmtCmd`, `newSchemaGenerateCmd`). No package-level command or flag variables, no `init()`.
- Root sets `SilenceUsage: true` and leaves `SilenceErrors` false, so cobra prints `Error: ...` once. `Version: version` gives `--version`.
- `var version = "dev"` lives in `cmd` and is set at release with `-ldflags "-X github.com/SigNoz/primus.tools/<tool>/cmd.version=vX.Y.Z"`. Go doesn't stamp tags of nested modules, so this is required.
- `Execute` builds a signal-aware context (`signal.NotifyContext` with `os.Interrupt`, `syscall.SIGTERM`). Commands use `cmd.Context()`, `cmd.InOrStdin()`, `cmd.OutOrStdout()`, and every blocking call takes `ctx`.
- Group commands use singular nouns (`kyaml schema generate`); files are `<group>_<action>.go`.
- `RunE` stays thin: build inputs, call into `internal/`, write the result.

### Flags and env

- `cobraenv.Parse(cmd, "<tool>")` in root's `PersistentPreRunE` is the only env reader. Never call `os.Getenv` for settings. For a hyphenated tool name use underscores in the prefix (`"foo_bar"`).
- A flag used by one command is declared in that command's file. Flags shared by several commands go in a chunk in `cmd/config.go`: a zero-value struct with `RegisterFlags(cmd)` and `build...()`. A chunk's flags share a prefix (`--schema-*`). Only the logging chunk is persistent on root. Register every flag by its literal name; don't generate names.
- Flag help is a full sentence that names the allowed values.
- Use cobra's validation: `cobra.ExactArgs`, `MarkFlagRequired` (as `_ = cmd.MarkFlagRequired(...)` right after registering), flag groups. Env-filled flags count as set.
- Defaults live only in flag defaults and `Example`. Internal code never fills in missing input. Give every command an `Example` with neutral paths.
- Name a flag after the real identifier (`--session-id`, not `--session`). Pick implementations with `--<x>-provider` (a `pflag.Value`), not mode or mock switches.
- A file the tool processes is input, not settings (`--config` may point at it).

### Secrets

- The flag's help says to set it through the env var: `"The GitHub token for private schema sources. Set it with KYAML_GITHUB_TOKEN rather than on the command line."`
- Make targets pass it as env: `@KYAML_GITHUB_TOKEN="$$GITHUB_TOKEN" $(KYAML) validate ...`.
- Optional when the tool can work without it; required only when it can't.
- Never put a secret in a log or error, including a wrapped cause that might quote it. Name the flag, not the value.
- Hand it to a child process only through `exec.Cmd.Env`, never `os.Setenv`. For HTTP, pass an `http.Client` whose transport adds the header; don't touch `http.DefaultClient`.
- The tool reads only its own `<TOOL>_` variables. It doesn't read keychains, run `gh auth token` or read a generic `GITHUB_TOKEN`.

### Output and logging

- Add a `--log-level` chunk only when the tool has something to log. The handler is `slog.NewTextHandler(os.Stderr, ...)`.
- Anything that logs takes `*slog.Logger` as its first constructor argument. Never `slog.Default()` or `slog.SetDefault`.
- Log calls are single inline lines. Variable parts go in the message; the only attribute is `errors.Attr(err)`.
- Print the payload plainly, without helpers that reword or prettify it.

### Errors

Use `github.com/SigNoz/baseplate.go/errors`. The root `.golangci.yml` bans the stdlib `errors` package and `fmt.Errorf`.

- Create with a type and a code: `errors.New(errors.TypeInvalidInput, CodeLogLevelInvalid, "...")`. Codes are package-level vars, `errors.MustNewCode("snake_case")`.
- Types: `TypeInvalidInput` for bad flags, arguments or input files; `TypeNotFound` for something missing; `TypeInternal` for a failed dependency or I/O.
- Wrap with `errors.Wrapf(err, errors.TypeInternal, CodeReadFailed, "read %s", path)`, never `%w`. Pass through an error another layer already typed.
- No sentinel errors. Branch on type or code (`errors.IsNotFound`, `errors.Ast`, `errors.Asc`).
- Messages say "expected", never "want".
- Check every error, including `Close` and writes. A `default` branch that can't handle a case returns an error; never silently drop input.

### Types and code

- Values are built by `New<Type>` constructors that check their input. No `Validate()` methods. Constructors are nouns (`NewClient`).
- Optional settings use functional options in `option.go` (`type Option func(*options)`, `WithX`).
- Enums are `struct{ s string }` in their own file, values in a `var ( ... )` block prefixed with the type name, `New<Type>` rejecting unknown values, plus `String`, `MarshalText`, `UnmarshalText`.
- Prefer functions to types, and decode into types that already exist. Define an interface only for a second implementation or a test fake, where it is consumed.
- Use the standard library or an established library over hand-rolled code.
- No mutex without a real race.

### Style

- One concept per file, named after it; don't split one component across files.
- Order: `const`/`var` blocks (always parenthesized), exported types and functions, then unexported ones. Methods stay with their type.
- A blank line before each logical step (`if`, `for`, `switch`, `return`). A call and its error check stay together.
- Imports in three groups: standard library, third-party, then `github.com/SigNoz/...`.
- Receivers are role words (`formatter`, `validator`), the same on every method. Config chunks use `c`.
- Comment only what isn't obvious. No file or package comments, no comments that restate a name. Comments end with a period. A struct field's comment goes at the end of its line.

### Tests

- testify: `require` for preconditions, `assert` for expectations.
- Tables are `testCases := []struct{ name string; ... }`, run with `t.Run(testCase.name, ...)`. Case names are PascalCase joined by `_`. Fields say `expected...`, never `want`.
- Helpers start with `t`. Use `t.TempDir()` and `testdata/`. No network or credentials; fake HTTP with `httptest`.
- No tests for `cmd/`. No tests until the design is agreed. A bug fix adds a regression case.
- Mocks come from mockery, never by hand.

## Checks before a PR

From `<tool>/`, with primus set up (`PRIMUS_HOME`):

```sh
make checks
```

This runs primus's `go-fmt`, `go-deps`, `go-lint` and `go-test` (with `-race`), which pin the versions CI uses. Don't run bare tools instead. golangci-lint finds the root `.golangci.yml` on its own. Fix what `modernize` reports rather than excluding it. Keep dependencies on their latest versions (`go get -u -t ./...`, then `go mod tidy`); if the latest breaks the build, say so instead of holding back.

## CI and release

None of this exists yet; the first tool sets it up, and later tools copy it.

- A CI job per tool, filtered with `paths: <tool>/**`, calls the shared `signoz/primus.workflows` Go workflows with the tool's folder as the working directory.
- A release job runs on `<tool>/v*` tags: it strips the prefix (`VERSION=${TAG#<tool>/}`), builds each os/arch with `go build -trimpath -ldflags "-s -w -X github.com/SigNoz/primus.tools/<tool>/cmd.version=$VERSION"`, writes `checksums.txt` and uploads with `gh release upload`. goreleaser isn't used because monorepo tag prefixes are a paid feature.
- In primus, add the make target that downloads the pinned `<TOOL>_VERSION` asset.

## Commits and PRs

Semantic commit messages (`feat(kyaml): ...`). Fill in `.github/pull_request_template.md`. No machine-local paths in committed files.
