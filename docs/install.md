# Install

## Add the SDK

The SDK needs Go 1.24 or later.

```bash
go get github.com/pazti/Rizz-Base/sdk/go
```

The module path is the current one from `go.mod` in this repository. Releases of this SDK are tagged `sdk/go/vX.Y.Z`.

## Install the engine

The SDK is a client: it starts and talks to a local Rizzbase engine process, so the engine binary must be available.

Install the engine for your platform from the main Rizzbase repository, then either:

- put the `rizzbase` binary on your `PATH`, or
- set the `RIZZBASE_BINARY` environment variable to its full path, or
- pass `rizzbase.WithBinaryPath("/full/path/to/rizzbase")` when you create the client (see the [quickstart](quickstart.md)).

For an explicit install instead of searching `PATH`, call `InstallEngine` in code. See the [API](api.md) page and the README for the exact signature.

## Future hostname

Documentation for this SDK is planned at `go.sdk.rizzbase.tech`. That hostname is not live yet; there is no DNS for it and nothing is published there. Use this repository until then.
