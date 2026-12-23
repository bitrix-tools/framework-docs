---
title: Записать запрос в файл SqlTracker::writeFileLog
description: Метод SqlTracker::writeFileLog дописывает в файл журнала время запроса, текст SQL, стек вызовов и линию из дефисов. Без заданного файла метод ничего не пишет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `SqlTracker::writeFileLog` дописывает в файл журнала сведения об одном запросе: время, текст SQL и стек вызовов. Файл задает [startFileLog](start-file-log.md).

Сигнатура метода в классе `Bitrix\Main\Diag\SqlTracker`:

```php
public function writeFileLog($sql, $executionTime = 0.0, $additional = "", $traceSkip = 2)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| sql\* | `string` | Задает текст запроса |
| executionTime | `float` | Задает время запроса в секундах. По умолчанию — `0.0` |
| additional | `string` | Задает дополнительный текст для строки заголовка. По умолчанию — `""` |
| traceSkip | `int` | Задает число кадров стека, которые нужно пропустить. По умолчанию — `2` |

Сигнатура PHP не объявляет типы `sql`, `executionTime`, `additional` и `traceSkip`.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Если файл не задан, метод ничего не пишет и не создает файл.
- Запись состоит из строки `TIME: <время> SESSION: <идентификатор сессии>`, текста SQL, стека вызовов и линии из дефисов длиной в строку заголовка. Время округляется до шести знаков.
- Идентификатор сессии метод берет из сессии ядра. Если приложение не инициализировано или сессия не запущена, в записи остается `-`.
- Текст SQL метод печатает без общего отступа табуляцией: повторяющиеся табуляции в начале строк срезаются, пустые строки в начале пропускаются.
- Каждый кадр стека выводится строкой ` from <класс->метод()> <файл>:<строка>`.
- Запись дописывается в конец файла, а не перезаписывает его.
- Метод вызывается из объекта запроса при завершении измерения. Прикладному коду он обычно не нужен.

## Примеры

**Пример.** Код пишет в журнал одну запись о запросе и печатает начало файла. Идентификатор сессии код заменяет подписью, чтобы вывод не зависел от запроса. Блок `finally` удаляет файл:

```php
<?php
use Bitrix\Main\Diag\SqlTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = sys_get_temp_dir() . '/demo_sql_tracker.log';
$tracker = new SqlTracker();
$tracker->startFileLog($file);

$tracker->writeFileLog("SELECT COUNT(*)\n\tFROM b_user", 0.001);
$tracker->stopFileLog();

try
{
    $record = (string)file_get_contents($file);
    $record = preg_replace('/SESSION: \S+/', 'SESSION: <идентификатор сессии>', $record);
    $lines = explode("\n", $record);

    foreach (array_slice($lines, 0, 4) as $line)
    {
        echo $line . PHP_EOL;
    }
}
finally
{
    if (file_exists($file))
    {
        unlink($file);
    }
}
```

Код выведет начало записи: пустую строку, строку с временем и идентификатором сессии, еще одну пустую строку и первую строку SQL:

```text

TIME: 0.001 SESSION: <идентификатор сессии>

SELECT COUNT(*)
```

## Смотрите также

- [SqlTracker::startFileLog](start-file-log.md)
- [SqlTracker::stopFileLog](stop-file-log.md)
- [SqlTracker::getDepthBackTrace](get-depth-back-trace.md)
