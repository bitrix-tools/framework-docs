---
title: Записать сообщение Logger::log
description: Метод Logger::log проверяет уровень сообщения, подставляет значения из контекста через форматтер и передает строку наследнику для записи. Для неизвестного уровня метод выбрасывает исключение Psr\Log\InvalidArgumentException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Logger::log` записывает сообщение с заданным уровнем. Методы `error`, `warning`, `info` и другие методы PSR-3 вызывают `log` со своим уровнем.

Сигнатура метода в классе `Bitrix\Main\Diag\Logger`:

```php
public function log($level, string|\Stringable $message, array $context = []): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| level\* | `string` | Задает уровень сообщения — константу `Psr\Log\LogLevel`, например `LogLevel::ERROR` |
| message\* | `string` или `Stringable` | Задает сообщение. Форматтер заменяет метки вида `{ключ}` значениями из `context` |
| context | `array` | Задает значения для меток. По умолчанию — `[]` |

Тип `level` описывает назначение аргумента. Сигнатура PHP объявляет только типы `message` и `context`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Psr\Log\InvalidArgumentException` | Уровня `level` нет среди констант `Psr\Log\LogLevel`. Сообщение — `Log level {level} is unsupported.` |

## Особенности

Метод выполняет шаги по порядку.

1. Проверяет уровень. Если уровень ниже заданного в [setLevel](set-level.md), метод завершается без записи.
2. Добавляет в контекст ключ `level` с уровнем сообщения. Метка `{level}` в сообщении получает это значение.
3. Передает сообщение и контекст форматтеру. Если форматтер не задан, логгер создает [LogFormatter](../log-formatter/index.md).
4. Если строка от форматтера не пустая, передает ее наследнику в защищенный метод `logMessage`, а пустую строку пропускает.

Форматтер `LogFormatter` заменяет метки так:

- `{date}` — дата и время в формате `Y-m-d H:i:s`. Если в контексте нет ключа `date`, форматтер берет текущее время,
- `{host}` — значение `$_SERVER['HTTP_HOST']` или пустая строка,
- `{delimiter}` — строка из десяти дефисов,
- `{exception}` — класс, сообщение, код, файл и строка исключения `Throwable`,
- `{trace}` — стек вызовов из массива `debug_backtrace`,
- массивы и другие значения без `__toString` — результат `var_export`.

## Примеры

**Пример 1.** Логгер `FileLogger` пишет сообщение с уровнем и массивом во временный файл. Блок `finally` удаляет файл:

```php
<?php
use Bitrix\Main\Diag\FileLogger;
use Psr\Log\LogLevel;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = sys_get_temp_dir() . '/demo_api_units.log';

try
{
    $logger = new FileLogger($file);
    $logger->log(
        LogLevel::ERROR,
        "[{level}] Unit {code} has invalid rates {rates}\n",
        ['code' => 'kg', 'rates' => [0, -1]]
    );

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
[error] Unit kg has invalid rates array (
  0 => 0,
  1 => -1,
)
```

**Пример 2.** Код передает уровень, которого нет в PSR-3:

```php
<?php
use Bitrix\Main\Diag\FileLogger;
use Psr\Log\InvalidArgumentException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$logger = new FileLogger(sys_get_temp_dir() . '/demo_api_units.log');

try
{
    $logger->log('fatal', 'Import stopped');
}
catch (InvalidArgumentException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет `Log level fatal is unsupported.`. Логгер не создает файл, потому что метод выбрасывает исключение до записи.

## Смотрите также

- [Logger::setLevel](set-level.md)
- [Logger::setFormatter](set-formatter.md)
