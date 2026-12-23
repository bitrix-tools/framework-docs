---
title: Задать файл журнала SqlTracker::startFileLog
description: Метод SqlTracker::startFileLog задает путь к файлу, в который трекер дописывает сведения о запросах.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTracker::startFileLog` задает файл, в который трекер дописывает сведения о запросах. Сама запись идет в [writeFileLog](write-file-log.md).

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTracker`:

```php
public function startFileLog($filePath)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| filePath\* | `string` | Задает абсолютный путь к файлу журнала |

Сигнатура PHP не объявляет тип `filePath`.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод только запоминает путь. Файл не создается и не очищается: записи дописываются в конец, когда появляются.
- Значение приводится к строке.
- Пустой путь означает, что журнал выключен: [writeFileLog](write-file-log.md) ничего не пишет.
- Чтобы выключить журнал, вызовите [stopFileLog](stop-file-log.md).

## Примеры

**Пример.** Код задает файл журнала, выполняет запрос и печатает первые строки файла. Блок `finally` удаляет файл:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = sys_get_temp_dir() . '/demo_sql_tracker.log';
$connection = Application::getConnection();
$tracker = $connection->startTracker(true);
$tracker->startFileLog($file);

try
{
    $connection->queryScalar('SELECT COUNT(*) FROM ' . UserTable::getTableName());
}
finally
{
    $connection->stopTracker();
    $tracker->stopFileLog();
}

try
{
    echo file_exists($file) ? 'лог записан' : 'лог не записан';
}
finally
{
    if (file_exists($file))
    {
        unlink($file);
    }
}
```

Код выведет `лог записан`: запрос попал в файл журнала.

## Смотрите также

- [SqlTracker::writeFileLog](write-file-log.md)
- [SqlTracker::stopFileLog](stop-file-log.md)
