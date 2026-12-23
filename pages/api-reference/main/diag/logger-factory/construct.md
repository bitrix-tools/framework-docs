---
title: Создать фабрику логгеров LoggerFactory::__construct
description: Конструктор LoggerFactory создает фабрику логгеров. Аргументы задают, что фабрика возвращает вместо ненайденного логгера, реестр включенных логгеров и настройки вместо секции loggers файла .settings.php.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `LoggerFactory::__construct` создает фабрику логгеров. Без аргументов фабрика читает настройки из секции `loggers` файла `.settings.php` и вместо ненайденного логгера возвращает пустой логгер `Psr\Log\NullLogger`.

Сигнатура метода в классе `Bitrix\Main\Diag\LoggerFactory`:

```php
public function __construct(
    private readonly bool $alwaysReturnLogger = true,
    private readonly LoggerRegistry $loggerRegistry = new LoggerRegistry(),
    private ?array $configuration = null,
)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| alwaysReturnLogger | `bool` | Задает, что возвращают [createById](create-by-id.md) и [createDefault](create-default.md), если логгер не создан. При `true` методы возвращают `Psr\Log\NullLogger`, при `false` — `null`. По умолчанию — `true` |
| loggerRegistry | `Bitrix\Main\Diag\LoggerRegistry` | Задает реестр, который хранит признак «логгер включен». По умолчанию — новый объект [LoggerRegistry](../logger-registry/index.md) |
| configuration | `array` или `null` | Задает настройки логгеров в формате секции `loggers` — массив, где ключ — идентификатор логгера. По умолчанию — `null`, тогда фабрика читает секцию `loggers` из `.settings.php` |

## Особенности

- Фабрика читает секцию `loggers` один раз, при первом обращении к настройкам, и запоминает ее в объекте. После этого объект не видит изменений в настройках.
- Реестр `LoggerRegistry` хранит признак в параметре `logger_is_enabled_<идентификатор>` модуля `loggers`. Метод [createById](create-by-id.md) проверяет признак, если проверку не отключили аргументом `isCheckEnabledFromRegistry`.
- Аргумент `configuration` заменяет настройки из `.settings.php` для этой фабрики. Он удобен в тестах и примерах.

## Примеры

**Пример.** Код запрашивает логгер, которого нет в настройках, у двух фабрик. Первая возвращает пустой логгер, вторая — `null`:

```php
<?php
use Bitrix\Main\Diag\LoggerFactory;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$factory = new LoggerFactory(configuration: []);
echo get_class($factory->createById('vendor.units.missing', [], false, false)) . "\n";

$factory = new LoggerFactory(false, configuration: []);
var_dump($factory->createById('vendor.units.missing', [], false, false));
```

Код выведет:

```text
Psr\Log\NullLogger
NULL
```

## Смотрите также

- [LoggerFactory::createById](create-by-id.md)
- [LoggerFactory::createDefault](create-default.md)
