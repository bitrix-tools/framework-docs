---
title: Logger — базовый класс логгеров PSR-3
description: Абстрактный класс Bitrix\Main\Diag\Logger — основа логгеров ядра FileLogger, SysLogger и EventLogger. Класс реализует интерфейс PSR-3, отсекает сообщения по уровню и подставляет значения в сообщение через форматтер.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Diag`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Logger` — родитель логгеров ядра. Он наследует `Psr\Log\AbstractLogger` и поэтому реализует интерфейс PSR-3 `Psr\Log\LoggerInterface`. Объект наследника можно передать в любой код, который ждет логгер PSR-3.

Класс выполняет общую работу — проверяет уровень сообщения, отсекает сообщения ниже уровня из [setLevel](set-level.md) и подставляет значения из контекста через форматтер из [setFormatter](set-formatter.md). Наследник записывает готовую строку.

Логгер обычно получают из фабрики [LoggerFactory](../logger-factory/index.md) по идентификатору из файла `.settings.php`. Фабрика применяет ключи `level` и `formatter` из настроек только к наследникам `Logger`.

**Пример.** Логгер ядра `FileLogger` пишет сообщения уровня `warning` и выше во временный файл. Блок `finally` удаляет файл:

```php
<?php
use Bitrix\Main\Diag\FileLogger;
use Psr\Log\LogLevel;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = sys_get_temp_dir() . '/demo_api_units.log';

try
{
    $logger = new FileLogger($file);
    $logger->setLevel(LogLevel::WARNING);

    $logger->info("Import started\n");
    $logger->warning("Unit {code} skipped\n", ['code' => 'kg']);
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
Unit kg skipped
Rate -1 is invalid
```

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [log](log.md) | Записывает сообщение с заданным уровнем | |
| [setLevel](set-level.md) | Задает уровень, ниже которого логгер не пишет сообщения | |
| [setFormatter](set-formatter.md) | Задает форматтер сообщений | |

Устаревший метод `create` справочник не описывает. С версии 26.300.0 код отмечает его как `@deprecated`. Вместо него используйте [LoggerFactory::createById](../logger-factory/create-by-id.md).

## Уровни сообщений {#levels}

Уровень задают константами `Psr\Log\LogLevel`. В таблице уровни идут от самого важного к наименее важному.

| Константа | Значение | Приоритет syslog |
| --- | --- | --- |
| `LogLevel::EMERGENCY` | `emergency` | `LOG_EMERG` |
| `LogLevel::ALERT` | `alert` | `LOG_ALERT` |
| `LogLevel::CRITICAL` | `critical` | `LOG_CRIT` |
| `LogLevel::ERROR` | `error` | `LOG_ERR` |
| `LogLevel::WARNING` | `warning` | `LOG_WARNING` |
| `LogLevel::NOTICE` | `notice` | `LOG_NOTICE` |
| `LogLevel::INFO` | `info` | `LOG_INFO` |
| `LogLevel::DEBUG` | `debug` | `LOG_DEBUG` |

Класс хранит соответствие в защищенном статическом свойстве `$supportedLevels`. Логгер `SysLogger` передает приоритет из таблицы в функцию `syslog`.

## Наследники в модуле main {#implementations}

| Класс | Куда пишет | Аргументы конструктора |
| --- | --- | --- |
| [FileLogger](../file-logger/index.md) | В файл. Когда файл больше `maxSize` байт, логгер копирует его в файл с суффиксом `.old` и очищает | `fileName` — абсолютный путь к файлу, `maxSize` — размер в байтах, по умолчанию 1048576. Значение `0` отключает проверку размера |
| `Bitrix\Main\Diag\SysLogger` | В системный журнал функцией `syslog` | `prefix`, `flags`, `facility` — аргументы функции `openlog`. По умолчанию — `''`, `LOG_ODELAY`, `LOG_USER` |
| [Bitrix\Main\Diag\EventLogger](../event-logger/index.md) | В журнал событий через `CEventLog::Add` | `module`, `auditType` — модуль и тип события записи, `callback` — функция, которая получает контекст и исходное сообщение и возвращает массив полей для `CEventLog::Add` |

Логгер `FileLogger` не добавляет перевод строки в конец сообщения. Добавляйте `\n` в сообщение сами.

## Как написать свой логгер {#extend}

Наследник реализует защищенный абстрактный метод `logMessage(string $level, string $message)`. Метод [log](log.md) вызывает его с уровнем и сообщением, в котором форматтер уже заменил метки. Наследник читает исходное сообщение и контекст из защищенных свойств `$message` и `$context`. Например, так делает класс `EventLogger`.

**Пример.** Логгер `DemoMemoryLogger` собирает сообщения в массив:

```php
<?php
use Bitrix\Main\Diag\Logger;
use Psr\Log\LogLevel;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoMemoryLogger extends Logger
{
    public array $lines = [];

    protected function logMessage(string $level, string $message)
    {
        $this->lines[] = $level . ': ' . $message;
    }
}

$logger = new DemoMemoryLogger();
$logger->setLevel(LogLevel::NOTICE);

$logger->debug('Rate loaded');
$logger->notice('Unit {code} added', ['code' => 'kg']);
$logger->critical('Import stopped');

echo implode("\n", $logger->lines);
```

Код выведет:

```text
notice: Unit kg added
critical: Import stopped
```

## Наследование

Класс наследует `Psr\Log\AbstractLogger` и реализует интерфейс `Psr\Log\LoggerInterface`.

### Унаследованные методы

Трейт `Psr\Log\LoggerTrait` объявляет методы `emergency`, `alert`, `critical`, `error`, `warning`, `notice`, `info` и `debug`. Каждый из них вызывает [log](log.md) со своим уровнем.

## Смотрите также

- [LoggerFactory](../logger-factory/index.md)
- [LogFormatter](../log-formatter/index.md)
- [Логгеры](../../../../advanced/logger.md)
