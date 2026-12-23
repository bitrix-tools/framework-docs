---
title: Создать логгер по идентификатору LoggerFactory::createById
description: Метод LoggerFactory::createById создает логгер по идентификатору из секции loggers файла .settings.php. Если логгера нет в настройках, метод возвращает логгер по умолчанию, а если логгер выключен — пустой логгер или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `LoggerFactory::createById` создает логгер по идентификатору из секции `loggers` файла `.settings.php`. Формат настроек — на странице [LoggerFactory](index.md#settings).

Сигнатура метода в классе `Bitrix\Main\Diag\LoggerFactory`:

```php
public function createById(
    string $id,
    array $params = [],
    bool $isCheckEnabledFromRegistry = true,
    bool $returnDefaultLoggerIfNotExists = true,
): ?LoggerInterface
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `string` | Задает идентификатор логгера — ключ в секции `loggers` |
| params | `array` | Задает аргументы для функции из ключа `constructor`. Метод отбрасывает ключи массива и передает значения по порядку. С ключами `className` и `constructorParams` метод не использует аргумент. По умолчанию — `[]` |
| isCheckEnabledFromRegistry | `bool` | Задает, проверять ли, что логгер включен в реестре [LoggerRegistry](../logger-registry/index.md). При `false` метод создает логгер без проверки. По умолчанию — `true` |
| returnDefaultLoggerIfNotExists | `bool` | Задает, возвращать ли логгер [createDefault](create-default.md), если логгер включен, но в настройках его нет. По умолчанию — `true` |

## Возвращаемое значение

Метод возвращает объект с интерфейсом `Psr\Log\LoggerInterface` или `null`.

| Условие | Результат |
| --- | --- |
| Логгер включен или проверка отключена, логгер есть в настройках | Логгер из настроек |
| Логгер включен или проверка отключена, в настройках логгера нет, `returnDefaultLoggerIfNotExists` равен `true` | Результат [createDefault](create-default.md) |
| Логгер выключен или не создан, фабрику создали с `alwaysReturnLogger` = `true` | `Psr\Log\NullLogger` |
| Логгер выключен или не создан, фабрику создали с `alwaysReturnLogger` = `false` | `null` |

## Особенности

- По умолчанию метод создает логгер из настроек, только если параметр `logger_is_enabled_<идентификатор>` модуля `loggers` равен `Y`. Метод `LoggerRegistry::enable` включает логгер. Если логгер есть в `.settings.php`, но не включен, метод возвращает пустой логгер `NullLogger` или `null` — в зависимости от `alwaysReturnLogger`.
- Метод создает новый объект логгера при каждом вызове.
- Если логгер — наследник [Logger](../logger/index.md), метод передает ему значения ключей `level` и `formatter`. Остальные логгеры эти ключи не получают.
- Метод не перехватывает ошибки создания логгера. Если класса из `className` нет, PHP выбрасывает `Error`.

## Примеры

**Пример 1.** Функция из ключа `constructor` получает аргументы из `params` и создает логгер с именем файла по коду единицы. Код отключает проверку реестра и удаляет файл в блоке `finally`:

```php
<?php
use Bitrix\Main\Diag\FileLogger;
use Bitrix\Main\Diag\LoggerFactory;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$factory = new LoggerFactory(
    configuration: [
        'vendor.units.import' => [
            'constructor' => static function (string $code)
            {
                return new FileLogger(sys_get_temp_dir() . '/demo_api_' . $code . '.log');
            },
        ],
    ],
);
$file = sys_get_temp_dir() . '/demo_api_kg.log';

try
{
    $logger = $factory->createById('vendor.units.import', ['kg'], false);
    $logger->error("Rate {rate} is invalid\n", ['rate' => -1]);

    echo file_get_contents($file);
}
finally
{
    if (file_exists($file))
    {
        unlink($file);
    }
}
```

Код выведет:

```text
Rate -1 is invalid
```

**Пример 2.** Код запрашивает логгер, которого нет в настройках, с проверкой реестра и без нее. На сайте без константы `LOG_FILENAME` логгер по умолчанию тоже пустой:

```php
<?php
use Bitrix\Main\Diag\LoggerFactory;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$factory = new LoggerFactory(false, configuration: []);

var_dump($factory->createById('vendor.units.missing'));
var_dump($factory->createById('vendor.units.missing', [], false));
echo get_class((new LoggerFactory(configuration: []))->createById('vendor.units.missing')) . "\n";
```

Код выведет:

```text
NULL
NULL
Psr\Log\NullLogger
```

## Смотрите также

- [LoggerFactory::createDefault](create-default.md)
- [Logger::setLevel](../logger/set-level.md)
- [Logger::setFormatter](../logger/set-formatter.md)
