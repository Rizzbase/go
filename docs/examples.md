# Examples

Start with the [quickstart](quickstart.md): it creates a project, a collection and a document in one short program.

## In this repository

- The [README](../README.md) contains the worked examples for creating and opening projects and for collection and document operations. Use it as the reference while this scaffold grows.
- `cmd/conformance` holds the conformance runner used to check this SDK against the shared fixtures.

## Running an example

1. Install the engine binary (see [Install](install.md)).
2. Point the SDK at it with `rizzbase.WithBinaryPath(...)`, the `RIZZBASE_BINARY` environment variable, or your `PATH`.
3. Run your program with `go run`.

Examples are being collected here as the documentation grows. Nothing on this page is published yet: the future `go.sdk.rizzbase.tech` hostname is planned, not live.
