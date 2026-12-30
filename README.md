# go-config

[Читать на русском](README.ru.md)

Go module for reading application settings from environment variables and a `KEY=VALUE` file, with optional HashiCorp Vault support.

## Install

Requires Go 1.24.0 or later.

```sh
go get github.com/Ruslan-Shevyrev/go-config@v1.0.0
```

## Quick start

Create an `app.conf` file in your application's working directory.

```ini
APP_PORT=8080
```

```go
package main

import (
	"fmt"
	"log"

	"github.com/Ruslan-Shevyrev/go-config"
)

func main() {
	cfg, err := config.New("app.conf", "", "", "", nil)
	if err != nil {
		log.Fatal(err)
	}

	port, err := cfg.GetParameter("APP_PORT")
	if err != nil {
		log.Fatal(err)
	}

	fmt.Println(port)
}
```

`GetParameter` checks the environment first, then the file. An empty environment variable still takes precedence. Pass an empty file path to read settings from the environment only. The file parser ignores blank lines and lines beginning with `#` or `;`, and trims whitespace around keys and values.

## Use Vault

Pass the Vault service name, certificate path, and URL to `config.New` in that order after the config file path. For empty arguments, the constructor looks up `VAULT_SERVICE_NAME`, `VAULT_CERT_PATH`, and `VAULT_URL` in the environment and config file. Vault is enabled when a service name is set. The last argument to `config.New` accepts a custom logger.

Call `cfg.GetVaultParameter(secretPath, name)` to look up a named value at a Vault secret path. If Vault is disabled, returns an error, or returns an empty value, the method falls back to `GetParameter(name)`.

## Author

<a href="https://github.com/Ruslan-Shevyrev">
	<img src="https://github.com/Ruslan-Shevyrev/ruslan-shevyrev/blob/main/logo/ruslan-shevyrev-logo-signature-transparent.svg" width="260" alt="Ruslan Shevyrev on GitHub">
</a>
