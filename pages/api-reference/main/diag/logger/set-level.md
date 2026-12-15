---
title: Задать уровень сообщений Logger::setLevel
description: Метод Logger::setLevel задает уровень, ниже которого логгер не пишет сообщения. Метод пропускает неизвестный уровень без ошибки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Logger::setLevel` задает уровень, ниже которого логгер не пишет сообщения. Например, после `setLevel(LogLevel::WARNING)` логгер пишет сообщения `warning`, `error`, `critical`, `alert` и `emergency`, а `notice`, `info` и `debug` пропускает.

Сигнатура метода в классе `Bitrix\Main\Diag\Logger`:

```php
public function setLevel(string $level)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| level\* | `string` | Задает уровень — константу `Psr\Log\LogLevel`. Порядок уровней — на странице [Logger](index.md#levels) |

## Возвращаемое значение

Метод возвращает объект логгера, поэтому вызов можно продолжить цепочкой.

## Особенности

- Если уровня нет среди констант `Psr\Log\LogLevel`, метод не меняет уровень и не сообщает об ошибке.
- Пока уровень не задан, логгер пишет сообщения всех уровней. Чтобы снова писать все сообщения, задайте `LogLevel::DEBUG`.
- Фабрика [LoggerFactory](../logger-factory/index.md) вызывает метод сама, если в настройках логгера есть ключ `level`.

## Примеры

**Пример.** Логгер `DemoMemoryLogger` собирает сообщения в массив. Код задает уровень `warning`, затем пробует задать неизвестный уровень:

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

$logger =
    (new DemoMemoryLogger())
        ->setLevel(LogLevel::WARNING)
        ->setLevel('verbose')
;

$logger->info('Import started');
$logger->warning('Unit kg skipped');
$logger->error('Rate is invalid');

echo implode("\n", $logger->lines);
```

Код выведет:

```text
warning: Unit kg skipped
error: Rate is invalid
```

Метод пропустил уровень `verbose`, и логгер оставил уровень `warning`.

## Смотрите также

- [Logger::log](log.md)
- [LoggerFactory::createById](../logger-factory/create-by-id.md)
