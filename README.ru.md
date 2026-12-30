# go-config

[Read in English](README.md)

Модуль Go для чтения настроек приложения из переменных окружения и файла формата `КЛЮЧ=ЗНАЧЕНИЕ`. При необходимости можно подключить HashiCorp Vault.

## Установка

Требуется Go 1.24.0 или новее.

```sh
go get github.com/Ruslan-Shevyrev/go-config@v1.0.0
```

## Быстрый старт

Создай файл `app.conf` в рабочей папке приложения.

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

`GetParameter` сначала ищет значение в окружении, затем в файле. Даже пустая переменная окружения имеет приоритет. Чтобы читать настройки только из окружения, передай пустой путь к файлу. При чтении файла модуль пропускает пустые строки и строки, начинающиеся с `#` или `;`, а также удаляет пробелы по краям ключей и значений.

## Подключение Vault

После пути к файлу конфигурации передай в `config.New` имя сервиса Vault, путь к сертификату и URL в этом порядке. Если аргумент пустой, конструктор ищет соответствующую настройку в окружении и файле по ключам `VAULT_SERVICE_NAME`, `VAULT_CERT_PATH` и `VAULT_URL`. Vault подключается, если задано имя сервиса. Последним аргументом в `config.New` можно передать свой логгер.

Вызови `cfg.GetVaultParameter(secretPath, name)`, чтобы прочитать значение по имени и пути секрета в Vault. Если Vault отключён, вернул ошибку или пустое значение, метод вызывает `GetParameter(name)`.

## Author

<a href="https://github.com/Ruslan-Shevyrev">
	<img src="https://github.com/Ruslan-Shevyrev/ruslan-shevyrev/blob/main/logo/ruslan-shevyrev-logo-signature-transparent.svg" width="260" alt="Ruslan Shevyrev on GitHub">
</a>
