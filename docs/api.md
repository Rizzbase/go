# API

This page summarizes the main surface of the Go SDK. The [README](../README.md) remains the source of truth for exact signatures until the future `go.sdk.rizzbase.tech` site exists (planned, not live).

## Client setup

- `New(path, passphrase, opts...)` creates a client for a `.rizz` file.
- `WithBinaryPath(path)` points the client at a specific engine binary.
- `Open(ctx)` opens an existing project; `Create(ctx, name)` creates one.
- `Close()` closes the client.

## Collections and documents

- `CreateCollection(ctx, name, schema)`
- `CreateDocument(ctx, collection, document)` returns the new document ID.
- `FindDocuments` / document lookup, `UpdateDocument`, `DeleteDocument` and `CountDocuments` cover everyday document work; see the README for exact signatures.

## Engine install

- `InstallEngine` installs the engine explicitly instead of searching `PATH` or `RIZZBASE_BINARY`.

## Errors

Common sentinel errors and codes include `ErrClosed`, `ErrCollectionNotFound`, `ErrDocumentNotFound`, `ErrInvalidPassphrase`, `ErrLocked`, `ErrNoBinary`, `ErrProtocol`, `ErrTimeout`, `ErrUnsupportedVersion` and `ErrValidation`, plus codes such as `CodeFileNotFound` (used in the [quickstart](quickstart.md) to create a missing project).

Check errors with `errors.Is`.
