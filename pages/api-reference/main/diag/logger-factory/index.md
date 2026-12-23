---
title: LoggerFactory — фабрика логгеров
description: Класс Bitrix\Main\Diag\LoggerFactory создает логгер PSR-3 по идентификатору из секции loggers файла .settings.php или логгер по умолчанию, который пишет в файл из константы LOG_FILENAME.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Diag`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Фабрика `LoggerFactory` создает логгер по идентификатору, например `vendor.units.import`. Код модуля получает логгер с интерфейсом `Psr\Log\LoggerInterface` и не знает, куда логгер пишет сообщения — в файл, в системный журнал или в журнал событий. Класс логгера и его настройки задает администратор в секции `loggers` файла `.settings.php`.

Метод [createById](create-by-id.md) создает логгер по идентификатору. Метод [createDefault](create-default.md) создает логгер по умолчанию, который пишет в файл из константы `LOG_FILENAME`. Функция `AddMessage2Log` получает логгер через этот метод.

Фабрика заменяет устаревший метод `Logger::create`. Этот метод вызывает `createById` с такими настройками, что фабрика не проверяет, включен ли логгер, и не подставляет логгер по умолчанию. Вместо пустого логгера фабрика возвращает `null`.

Класс объявлен `final`, наследовать его нельзя.

## Как настроить логгер {#settings}

Логгер описывают в секции `loggers` файла `.settings.php` или `.settings_extra.php` — в каталоге `/local/`, если файл там есть, иначе в `/bitrix/`. Ключ массива — идентификатор логгера. Фабрика не читает секцию `loggers` из файла `.settings.php` модуля.

```php
return [
    'loggers' => [
        'value' => [
            'vendor.units.import' => [
                'className' => \Bitrix\Main\Diag\FileLogger::class,
                'constructorParams' => ['/var/log/php/units-import.log'],
                'level' => \Psr\Log\LogLevel::WARNING,
            ],
        ],
        'readonly' => true,
    ],
];
```

| Ключ | Описание |
| --- | --- |
| `className` | Задает класс логгера. Фабрика создает объект через `new` и передает в конструктор значения из `constructorParams` |
| `constructorParams` | Задает массив аргументов конструктора или функцию без аргументов, которая возвращает такой массив. Фабрика отбрасывает ключи массива и передает значения по порядку |
| `constructor` | Задает функцию, которая создает и возвращает логгер. Фабрика передает в функцию значения из аргумента `params` метода [createById](create-by-id.md). Если задан `className`, фабрика не читает ключ `constructor` |
| `level` | Задает уровень, ниже которого логгер не пишет сообщения, — константу `Psr\Log\LogLevel`. Фабрика передает значение в [Logger::setLevel](../logger/set-level.md) |
| `formatter` | Задает код сервиса форматтера в [ServiceLocator](../../di/service-locator/index.md). Фабрика передает сервис в [Logger::setFormatter](../logger/set-formatter.md). Если сервиса нет, логгер оставляет форматтер по умолчанию |

Ключи `level` и `formatter` работают, только если логгер — наследник [Logger](../logger/index.md).

{% note warning "" %}

По умолчанию `createById` создает логгер из настроек, только если логгер включен. Логгер включен, если параметр `logger_is_enabled_<идентификатор>` модуля `loggers` равен `Y`. Метод `enable` класса [`Bitrix\Main\Diag\LoggerRegistry`](../logger-registry/index.md) включает логгер, метод `disable` — выключает. Для выключенного логгера фабрика возвращает пустой логгер `Psr\Log\NullLogger`, и сообщения никуда не попадают.

{% endnote %}

**Пример.** Код передает настройки логгера в конструктор фабрики вместо файла `.settings.php`. Логгер пишет предупреждение во временный файл, блок `finally` удаляет файл:

```php
<?php
use Bitrix\Main\Diag\FileLogger;
use Bitrix\Main\Diag\LoggerFactory;
use Bitrix\Main\Diag\LoggerRegistry;
use Psr\Log\LogLevel;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = sys_get_temp_dir() . '/demo_api_units.log';
$factory = new LoggerFactory(
    configuration: [
        'vendor.units.import' => [
            'className' => FileLogger::class,
            'constructorParams' => [$file],
            'level' => LogLevel::WARNING,
        ],
    ],
);

try
{
    echo get_class($factory->createById('vendor.units.import')) . "\n";

    (new LoggerRegistry())->enable('vendor.units.import');

    $logger = $factory->createById('vendor.units.import');
    echo get_class($logger) . "\n";

    $logger->info("Import started\n");
    $logger->warning("Unit {code} skipped\n", ['code' => 'kg']);

    echo file_get_contents($file);
}
finally
{
    (new LoggerRegistry())->disable('vendor.units.import');
    if (file_exists($file))
    {
        unlink($file);
    }
}
```

Код выведет:

```text
Psr\Log\NullLogger
Bitrix\Main\Diag\FileLogger
Unit kg skipped
```

Первый вызов возвращает пустой логгер, потому что логгер еще не включен. Сообщение уровня `info` ниже уровня `warning` из настроек, и логгер его не пишет.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает фабрику | |
| [createById](create-by-id.md) | Создает логгер по идентификатору из настроек | |
| [createDefault](create-default.md) | Создает логгер по умолчанию | |

## Смотрите также

- [Logger](../logger/index.md)
- [ServiceLocator](../../di/service-locator/index.md)
- [Логгеры](../../../../advanced/logger.md)
- [Конфигурация ядра — секция loggers](../../../../framework/settings.md#loggers)
