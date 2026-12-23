---
title: Задать форматтер сообщений Logger::setFormatter
description: Метод Logger::setFormatter задает объект, который превращает сообщение и контекст в строку для записи. Без форматтера логгер использует LogFormatter.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Logger::setFormatter` задает форматтер — объект, который превращает сообщение и контекст в строку для записи. Без форматтера логгер создает [LogFormatter](../log-formatter/index.md) при первой записи. Он заменяет метки `{ключ}` в сообщении значениями из контекста.

Сигнатура метода в классе `Bitrix\Main\Diag\Logger`:

```php
public function setFormatter(LogFormatterInterface $formatter)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| formatter\* | `Bitrix\Main\Diag\LogFormatterInterface` | Задает форматтер |

## Возвращаемое значение

Метод возвращает объект логгера, поэтому вызов можно продолжить цепочкой.

## Особенности

Интерфейс [LogFormatterInterface](../log-formatter-interface/index.md) требует один метод — [format](../log-formatter-interface/format.md). В модуле `main` его реализуют два класса.

| Класс | Что возвращает |
| --- | --- |
| `Bitrix\Main\Diag\LogFormatter` | Сообщение, в котором форматтер заменил метки `{ключ}` значениями из контекста. Конструктор принимает `showArguments` — выводить ли значения аргументов в стеке вызовов, и `argMaxChars` — длину, больше которой форматтер сокращает строковые аргументы, по умолчанию `30` |
| `Bitrix\Main\Diag\JsonLinesFormatter` | Контекст в формате JSON одной строкой. Форматтер не использует сообщение. Конструктор принимает `lineFeed` — добавлять ли перевод строки в конец, по умолчанию `true` |

Логгер передает форматтеру контекст с ключом `level`, поэтому `JsonLinesFormatter` выводит уровень сообщения.

Фабрика [LoggerFactory](../logger-factory/index.md) вызывает метод сама, если в настройках логгера есть ключ `formatter` с кодом сервиса в [ServiceLocator](../../di/service-locator/index.md).

## Примеры

**Пример 1.** Логгер `FileLogger` пишет контекст сообщения в формате JSON Lines во временный файл. Блок `finally` удаляет файл:

```php
<?php
use Bitrix\Main\Diag\FileLogger;
use Bitrix\Main\Diag\JsonLinesFormatter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = sys_get_temp_dir() . '/demo_api_units.jsonl';

try
{
    $logger =
        (new FileLogger($file))
            ->setFormatter(new JsonLinesFormatter())
    ;

    $logger->warning('Unit skipped', ['code' => 'kg', 'rate' => -1]);
    $logger->info('Unit added', ['code' => 'g']);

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
{"code":"kg","rate":-1,"level":"warning"}
{"code":"g","level":"info"}
```

**Пример 2.** Свой форматтер `DemoUpperFormatter` добавляет уровень в начало строки и переводит сообщение в верхний регистр:

```php
<?php
use Bitrix\Main\Diag\FileLogger;
use Bitrix\Main\Diag\LogFormatterInterface;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUpperFormatter implements LogFormatterInterface
{
    public function format($message, array $context = []): string
    {
        return '[' . $context['level'] . '] ' . mb_strtoupper((string)$message) . "\n";
    }
}

$file = sys_get_temp_dir() . '/demo_api_units.log';

try
{
    $logger = new FileLogger($file);
    $logger->setFormatter(new DemoUpperFormatter());
    $logger->error('Unit kg skipped');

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

Код выведет `[error] UNIT KG SKIPPED`.

## Смотрите также

- [Logger::log](log.md)
- [LoggerFactory](../logger-factory/index.md)
