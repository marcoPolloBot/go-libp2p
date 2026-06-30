# AGENTS.md

## Cursor Cloud specific instructions

`go-libp2p` is the Go implementation of the libp2p networking stack. It is a
**library**, not a standalone server; the runnable artifacts live under
`examples/`. The repo is a **multi-module** workspace: the root module
(`github.com/libp2p/go-libp2p`), plus separate modules under `examples/`,
`test-plans/`, `scripts/test_analysis/`, and nested example modules
(`examples/ipfs-camp-2019`, `examples/pubsub/chat`,
`examples/pubsub/basic-chat-with-rendezvous`). Run `go` commands from within the
relevant module's directory.

### Go toolchain gotcha (important)
The system `go` binary is older than the repo requirement (root `go.mod` needs
`go 1.25.7`). Toolchain selection is handled by `GOTOOLCHAIN=go1.25.7+auto`,
persisted via `go env -w` (the update script sets this). Do **not** unset it:
several submodules declare a bare `go 1.24` directive, and with the default
`auto` an older `go` binary tries to download a non-existent `go1.24` toolchain
and fails. The `+auto` suffix keeps `1.25.7` as a floor while still allowing an
upgrade if a module ever requires a newer version.

### Lint / test / build / run
- Lint: `golangci-lint run ./...` (config `.golangci.yml`, **v2** format).
  `golangci-lint` (v2.5.0) is installed at `$(go env GOPATH)/bin` (i.e.
  `~/go/bin`), which is not on `PATH` by default — invoke it by full path or add
  that dir to `PATH`. `go vet ./...` and `gofmt` also work.
- Test: `go test ./...` from the root. CI wraps this in a `test_analysis` helper
  (`scripts/test_analysis`) for flakiness tracking, but plain `go test` is
  sufficient locally. The full suite is large and includes networking tests;
  scope to specific packages when iterating.
- Build: `go build ./...` (root) and `cd examples && go build ./...`.
- Run (hello-world): the `echo` example exercises core functionality (Host,
  Swarm, streams, peerstore, multiaddr). From `examples/echo`:
  `go build -o /tmp/echo .`, then start a listener
  `/tmp/echo -l 10000 -insecure` and dial it from another shell
  `/tmp/echo -l 10001 -d <listener-multiaddr> -insecure`. See `examples/README.md`
  for the full list of runnable examples.
