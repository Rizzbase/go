# Rizzbase Go SDK documentation

This folder is a proof scaffold for the Go SDK documentation. It is not a published docs site yet.

The future home of this documentation is `go.sdk.rizzbase.tech`. That hostname is planned only: it is not live, and no DNS has been set up for it. Until then, the [README](../README.md) in this repository is the source of truth, and these pages summarize it.

## Contents

- [Install](install.md) — add the SDK to a Go module and install the engine
- [Quickstart](quickstart.md) — create a project, a collection and a document
- [API](api.md) — main types, functions and errors
- [Examples](examples.md) — runnable examples in this repository
- [Contributing](contributing.md) — a short note on working in this repository

## What the SDK is

The Go SDK is a client for a local Rizzbase engine process. A database is a single encrypted `.rizz` file on your machine. There is no cloud database and no account: the engine runs locally and talks to this SDK over a local socket.
