---
title: Создать файловый логгер FileLogger::__construct
description: Конструктор FileLogger задает путь к файлу и его максимальный размер в байтах. Значение 0 отключает ротацию, по умолчанию размер — 1 Мб.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `FileLogger::__construct` создает логгер, который пишет сообщения в заданный файл. Второй аргумент ограничивает размер файла.

Сигнатура метода в классе `Bitrix\Main\Diag\FileLogger`:

```php
public function __construct(string $fileName, ?int $maxSize = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileName\* | `string` | Задает абсолютный путь к файлу. Каталог должен существовать, а у пользователя PHP должны быть права на запись |
| maxSize | `int` или `null` | Задает максимальный размер файла в байтах. Значение `0` или отрицательное число отключает проверку размера. По умолчанию — `null`, тогда размер равен 1048576 байт, то есть 1 Мб |

{% note warning "" %}

Храните файл вне корневого каталога сайта. Файл внутри корневого каталога можно открыть по HTTP, если веб-сервер не запрещает это. То же относится к копии с суффиксом `.old`.

{% endnote %}

## Особенности

- Конструктор не проверяет путь и не создает файл. Файл появляется при первом сообщении.
- Логгер проверяет размер перед записью, поэтому файл может превысить `maxSize` на длину последнего сообщения.
- Если файл уже больше `maxSize`, логгер копирует его в файл с суффиксом `.old` и очищает. Подробнее — в разделе [Ротация файла](index.md#rotation).

## Примеры

**Пример.** Код ограничивает размер файла десятью байтами. Перед третьим сообщением файл больше лимита, и логгер переносит первые два сообщения в файл `.old`:

```php
<?php
use Bitrix\Main\Diag\FileLogger;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = sys_get_temp_dir() . '/demo_api_units.log';

try
{
    $logger = new FileLogger($file, 10);
    $logger->info("add kg\n");
    $logger->info("add g\n");
    $logger->info("add t\n");

    echo "old:\n" . file_get_contents($file . '.old');
    echo "current:\n" . file_get_contents($file);
}
finally
{
    foreach ([$file, $file . '.old'] as $path)
    {
        if (file_exists($path))
        {
            unlink($path);
        }
    }
}
```

Код выведет:

```text
old:
add kg
add g
current:
add t
```

## Смотрите также

- [Logger::setLevel](../logger/set-level.md)
- [Logger::setFormatter](../logger/set-formatter.md)
- [LoggerFactory::createById](../logger-factory/create-by-id.md)
