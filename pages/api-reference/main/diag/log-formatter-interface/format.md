---
title: Сформировать строку сообщения LogFormatterInterface::format
description: Метод LogFormatterInterface::format превращает сообщение и контекст в готовую строку, которую логгер записывает. Реализация сама решает, как использовать сообщение и контекст.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `LogFormatterInterface::format` возвращает готовую строку сообщения. Реализация сама решает, как использовать сообщение с метками и массив контекста.

Сигнатура метода в интерфейсе `Bitrix\Main\Diag\LogFormatterInterface`:

```php
public function format($message, array $context = []): string;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| message\* | `mixed` | Задает сообщение логгера. Может содержать метки вида `{ключ}` |
| context | `array` | Задает данные сообщения: значения меток, уровень и служебные ключи. По умолчанию — пустой массив |

Сигнатура PHP не объявляет тип `message`.

## Возвращаемое значение

Метод возвращает строку, которую логгер записывает как есть. Пустая строка означает, что записывать нечего.

## Особенности

- Метод вызывается из логгера до записи: [Logger](../logger/index.md) передает сюда сообщение и контекст, в который уже добавлен ключ `level`.
- Замена меток и формат строки — дело реализации. Интерфейс не требует ни заменять метки, ни добавлять перевод строки.
- Реализация `JsonLinesFormatter` не использует сообщение вовсе: строка собирается только из контекста.

## Примеры

**Пример 1.** Класс `DemoFormatter` реализует интерфейс и собирает строку из уровня и сообщения. Метки он не заменяет, потому что этого требует реализация:

```php
<?php
use Bitrix\Main\Diag\LogFormatterInterface;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoFormatter implements LogFormatterInterface
{
    public function format($message, array $context = []): string
    {
        $level = $context['level'] ?? 'info';

        return $level . ': ' . $message;
    }
}

echo (new DemoFormatter())->format('unit {code} not found', ['level' => 'error', 'code' => 'kg']);
```

Код выведет `error: unit {code} not found`.

**Пример 2.** Код подставляет `DemoFormatter` в логгер [FileLogger](../file-logger/index.md). Логгер пишет строку формата в файл, блок `finally` удаляет файл:

```php
<?php
use Bitrix\Main\Diag\FileLogger;
use Bitrix\Main\Diag\LogFormatterInterface;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoLevelFormatter implements LogFormatterInterface
{
    public function format($message, array $context = []): string
    {
        return ($context['level'] ?? 'info') . ': ' . $message . "\n";
    }
}

$file = sys_get_temp_dir() . '/demo_api_units.log';

try
{
    $logger = new FileLogger($file);
    $logger->setFormatter(new DemoLevelFormatter());
    $logger->error('unit kg not found');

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

Код выведет `error: unit kg not found`.

## Смотрите также

- [LogFormatterInterface](index.md)
- [LogFormatter::format](../log-formatter/format.md)
- [Logger::setFormatter](../logger/set-formatter.md)
