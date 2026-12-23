---
title: Выключить журнал SqlTracker::stopFileLog
description: Метод SqlTracker::stopFileLog очищает путь к файлу журнала, после чего трекер перестает писать записи о запросах.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTracker::stopFileLog` выключает запись в файл: очищает путь, который задал [startFileLog](start-file-log.md).

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTracker`:

```php
public function stopFileLog()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод не удаляет файл и не очищает его содержимое, а только забывает путь.
- После вызова [writeFileLog](write-file-log.md) ничего не пишет, пока путь не зададут снова.
- Собранные сведения о запросах остаются в трекере: [getQueries](get-queries.md), [getCounter](get-counter.md) и [getTime](get-time.md) работают как раньше.

## Примеры

**Пример.** Код пишет одну запись, выключает журнал и проверяет размер файла до и после второй записи. Блок `finally` удаляет файл:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = sys_get_temp_dir() . '/demo_sql_tracker.log';
$tracker = new SqlTracker();
$tracker->startFileLog($file);

$tracker->writeFileLog('SELECT 1', 0.001);
$size = filesize($file);

$tracker->stopFileLog();
$tracker->writeFileLog('SELECT 2', 0.002);

try
{
    var_dump(filesize($file) === $size);
}
finally
{
    if (file_exists($file))
    {
        unlink($file);
    }
}
```

Код выведет `bool(true)`: после выключения журнала размер файла не изменился.

## Смотрите также

- [SqlTracker::startFileLog](start-file-log.md)
- [SqlTracker::writeFileLog](write-file-log.md)
