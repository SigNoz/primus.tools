# Go templates

Replace `<tool>` with the tool's name, `<TOOL>` with its env prefix in capitals, and `<prefix>` with the prefix passed to `cobraenv.Parse` (the tool's name with dashes as underscores). The examples use a tool called `kyaml` with a `fmt` subcommand.

## main.go

```go
package main

import (
	"os"

	"github.com/SigNoz/primus.tools/kyaml/cmd"
)

func main() {
	if err := cmd.Execute(); err != nil {
		os.Exit(1)
	}
}
```

## cmd/root.go

```go
package cmd

import (
	"context"
	"os"
	"os/signal"
	"syscall"

	"github.com/spf13/cobra"

	"github.com/SigNoz/baseplate.go/cobraenv"
)

var (
	version = "dev"
)

func newRootCmd() *cobra.Command {
	loggingCfg := &loggingConfig{}

	rootCmd := &cobra.Command{
		Use:          "kyaml",
		Short:        "Format, diff and validate Kubernetes YAML",
		Version:      version,
		SilenceUsage: true,
		PersistentPreRunE: func(cmd *cobra.Command, _ []string) error {
			return cobraenv.Parse(cmd, "kyaml")
		},
	}

	loggingCfg.RegisterFlags(rootCmd)

	rootCmd.AddCommand(newFmtCmd(loggingCfg))

	return rootCmd
}

func Execute() error {
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()

	return newRootCmd().ExecuteContext(ctx)
}
```

Leave out `loggingCfg` if the tool logs nothing.

## cmd/config.go

```go
package cmd

import (
	"log/slog"
	"os"

	"github.com/spf13/cobra"

	"github.com/SigNoz/baseplate.go/errors"
)

var (
	CodeConfigInvalid = errors.MustNewCode("config_invalid")
)

type loggingConfig struct {
	LogLevel string
}

func (c *loggingConfig) RegisterFlags(cmd *cobra.Command) {
	flags := cmd.PersistentFlags()

	flags.StringVar(&c.LogLevel, "log-level", "info", "The level of the logger. Can be one of 'debug', 'info', 'warn', 'error'.")
}

func (c *loggingConfig) build() (*slog.Logger, error) {
	var level slog.Level
	if err := level.UnmarshalText([]byte(c.LogLevel)); err != nil {
		return nil, errors.Wrapf(err, errors.TypeInvalidInput, CodeConfigInvalid, "--log-level %q is invalid, expected one of 'debug', 'info', 'warn', 'error'", c.LogLevel)
	}

	return slog.New(slog.NewTextHandler(os.Stderr, &slog.HandlerOptions{Level: level})), nil
}
```

Add a chunk here only for flags that several commands share.

## cmd/fmt.go (a subcommand)

```go
package cmd

import (
	"github.com/spf13/cobra"

	"github.com/SigNoz/primus.tools/kyaml/internal/format"
)

func newFmtCmd(loggingCfg *loggingConfig) *cobra.Command {
	var cfg struct {
		check bool
	}

	fmtCmd := &cobra.Command{
		Use:   "fmt [path...]",
		Short: "Format YAML files in place, or stdin to stdout when no path is given",
		Example: `  kyaml fmt manifests/
  kyaml fmt --check manifests/
  cat deploy.yaml | kyaml fmt`,
		RunE: func(cmd *cobra.Command, args []string) error {
			ctx := cmd.Context()

			logger, err := loggingCfg.build()
			if err != nil {
				return err
			}

			formatter := format.NewFormatter(logger, format.WithCheck(cfg.check))

			if len(args) == 0 {
				return formatter.FormatStream(ctx, cmd.InOrStdin(), cmd.OutOrStdout())
			}

			return formatter.FormatPaths(ctx, args, cmd.OutOrStdout())
		},
	}

	fmtCmd.Flags().BoolVar(&cfg.check, "check", false, "Report files that would be reformatted and exit 1, without writing them.")

	return fmtCmd
}
```

## go.mod

```
module github.com/SigNoz/primus.tools/kyaml

go 1.27.3

require (
	github.com/SigNoz/baseplate.go v0.0.2
	github.com/spf13/cobra v1.10.2
)
```

Use the newest `go` directive and the latest versions; the numbers above only show the shape. Create it with `go mod init` and `go get`, not by hand.

## Makefile

```make
##@ General

.PHONY: help
help: ## Display this help.
	@awk 'BEGIN {FS = ":.*##"; printf "\nUsage:\n  make \033[36m<target>\033[0m\n"} /^[a-zA-Z_0-9-]+:.*?##/ { printf "  \033[36m%-15s\033[0m %s\n", $$1, $$2 } /^##@/ { printf "\n\033[1m%s\033[0m\n", substr($$0, 5) } ' $(MAKEFILE_LIST)

##@ Checks

.PHONY: checks
checks: go-checks ## Runs all checks.

.PHONY: go-checks
go-checks: ## Runs go checks.
	@make -f "$$PRIMUS_HOME/src/make/main.mk" go-fmt
	@make -f "$$PRIMUS_HOME/src/make/main.mk" go-deps
	@make -f "$$PRIMUS_HOME/src/make/main.mk" go-lint
	@make -f "$$PRIMUS_HOME/src/make/main.mk" go-test
```

## README.md

````markdown
# <tool>

<One sentence on what it does and which primus make target runs it.>

## Install

```sh
go install github.com/SigNoz/primus.tools/<tool>@vX.Y.Z
```

Release binaries are attached to each `<tool>/vX.Y.Z` release as `<tool>-<os>-<arch>`, with `checksums.txt`.

## Usage

```sh
<tool> <subcommand> [flags] [path...]
```

| Subcommand | What it does |
|---|---|
| `<subcommand>` | ... |

## Flags

Every flag can also be set with its environment variable. A flag on the command line wins over the variable, and an empty variable is ignored.

| Flag | Environment variable | Default | Description |
|---|---|---|---|
| `--log-level` | `<TOOL>_LOG_LEVEL` | `info` | One of `debug`, `info`, `warn`, `error`. |

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success. |
| 1 | Any error, including a check that found problems. |

## Development

```sh
make checks
```
````
