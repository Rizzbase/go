# Quickstart

Create a client for a `.rizz` project file, create the project if it does not exist, then work with collections and documents. This mirrors the example in the [README](../README.md).

```go
package main

import (
	"context"
	"errors"
	"log"

	rizzbase "github.com/pazti/Rizz-Base/sdk/go"
)

func main() {
	ctx := context.Background()

	db, err := rizzbase.New("/path/to/project.rizz", "correct horse battery staple",
		rizzbase.WithBinaryPath("/full/path/to/rizzbase"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()

	if err := db.Open(ctx); err != nil {
		if errors.Is(err, rizzbase.CodeFileNotFound) {
			if err := db.Create(ctx, "Personal journal"); err != nil {
				log.Fatal(err)
			}
		} else {
			log.Fatal(err)
		}
	}

	if _, err := db.CreateCollection(ctx, "entries", nil); err != nil {
		log.Fatal(err)
	}
	id, err := db.CreateDocument(ctx, "entries", map[string]any{
		"title": "First entry",
		"body":  "Hello from Go.",
	})
	if err != nil {
		log.Fatal(err)
	}
	log.Println("created document", id)
}
```

Notes:

- `WithBinaryPath` is optional when the engine is on your `PATH` or `RIZZBASE_BINARY` is set.
- Keep the passphrase out of source control; pass it in at runtime.
- See [Examples](examples.md) for runnable programs in this repository.
