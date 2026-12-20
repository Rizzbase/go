# Contributing

A short note for people working on this repository. The full guidance in the repository root takes precedence where it differs.

## Before you change code

- Run `gofmt` on changed Go files.
- Run the test suite and vet before opening a pull request:

```bash
go test -race ./...
go vet ./...
```

- Keep changes scoped to the Go SDK. This repository does not host the engine, the website, or the other SDKs.
- Do not commit secrets, passphrases, or generated `.rizz` project files.

## Documentation

- This `docs/` folder is a proof scaffold. Keep the [index](index.md) accurate: the future `go.sdk.rizzbase.tech` hostname is planned, not live, and nothing should be published or pointed at DNS from here.
- If the README and these pages disagree, fix the page that is wrong and say so in your pull request.
