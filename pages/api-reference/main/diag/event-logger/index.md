---
title: EventLogger — логгер, который пишет в журнал событий
description: Класс Bitrix\Main\Diag\EventLogger записывает сообщения PSR-3 в журнал событий через CEventLog::Add. Конструктор задает модуль и тип события, а функция может вычислить поля записи.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Diag`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `EventLogger` — логгер PSR-3, который пишет сообщения в журнал событий. Администратор видит записи в административном разделе вместе с событиями ядра и модулей. Используйте логгер для редких важных событий модуля, например ошибки обмена, отказа внешнего сервиса или подозрительного действия пользователя.

Журнал событий не подходит для отладочных и частых сообщений, потому что каждое сообщение становится строкой в базе данных. Для таких сообщений используйте [FileLogger](../file-logger/index.md). Сравнение логгеров ядра — в таблице на странице [Logger](../logger/index.md#implementations).

Создайте объект [конструктором](construct.md) или опишите логгер в секции `loggers` файла `.settings.php` и получите его из фабрики [LoggerFactory](../logger-factory/index.md).

**Пример.** Логгер пишет предупреждение в журнал событий. Код читает запись методом `CEventLog::GetList` и выводит ее поля. Блок `finally` удаляет записи с типом события из примера ORM-классом `EventLogTable` — у класса `CEventLog` нет метода, который удаляет записи:

```php
<?php
use Bitrix\Main\Diag\EventLogger;
use Bitrix\Main\EventLog\Internal\EventLogTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$auditType = 'DEMO_API_UNIT';

try
{
    $logger = new EventLogger('main', $auditType);
    $logger->warning('Unit {code} skipped', ['code' => 'kg']);

    $record = CEventLog::GetList(['ID' => 'DESC'], ['=AUDIT_TYPE_ID' => $auditType])->Fetch();

    foreach (['SEVERITY', 'MODULE_ID', 'AUDIT_TYPE_ID', 'ITEM_ID', 'DESCRIPTION'] as $field)
    {
        echo $field . ': ' . $record[$field] . PHP_EOL;
    }
}
finally
{
    $rows = EventLogTable::getList([
        'select' => ['ID'],
        'filter' => ['=AUDIT_TYPE_ID' => $auditType],
    ]);
    while ($row = $rows->fetch())
    {
        EventLogTable::delete($row['ID']);
    }
}
```

Код выведет:

```text
SEVERITY: WARNING
MODULE_ID: main
AUDIT_TYPE_ID: DEMO_API_UNIT
ITEM_ID: UNKNOWN
DESCRIPTION: Unit kg skipped
```

Логгер не передал идентификатор объекта, поэтому в поле `ITEM_ID` попало значение `UNKNOWN`.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает логгер с модулем, типом события и функцией для полей записи | |

## Как логгер пишет в журнал {#write}

Метод [log](../logger/log.md) базового класса проверяет уровень и подставляет значения из контекста через форматтер. Логгер передает готовую строку в метод `CEventLog::Add` с такими полями:

| Поле | Значение | Если значение пустое |
| --- | --- | --- |
| `SEVERITY` | Уровень сообщения в верхнем регистре, например `WARNING` | — |
| `AUDIT_TYPE_ID` | Тип события из конструктора | `UNKNOWN` |
| `MODULE_ID` | Модуль из конструктора | `UNKNOWN` |
| `ITEM_ID` | Пустая строка | `UNKNOWN` |
| `DESCRIPTION` | Сообщение после подстановки значений | — |

Последняя колонка показывает, что записывает метод `CEventLog::Add`, если значение пустое. Метод сам добавляет адрес запроса, IP-адрес, сайт и пользователя.

Если в конструктор передали функцию, логгер вызывает ее перед каждой записью. Функция получает контекст сообщения и исходное сообщение с метками. Ключи из массива, который она вернула, заменяют значения из таблицы. Подробнее — на странице [конструктора](construct.md).

- Метод `CEventLog::Add` пишет запись в таблицу журнала событий. Если в настройках главного модуля включили опцию «Записывать события в syslog (JSON)» или «Записывать события в файл (JSON)», метод дублирует запись в syslog или в файл. Для записи в файл заполните также опцию «Полный путь к файлу».
- Метод `CEventLog::Add` возвращает идентификатор записи, но логгер его не сохраняет и не возвращает.

## Наследование {#inheritance}

Класс наследует [Logger](../logger/index.md) и через него реализует интерфейс `Psr\Log\LoggerInterface`.

### Реализация методов базового класса {#implemented-methods}

| Метод | Особенность реализации |
| --- | --- |
| `logMessage(string $level, string $message)` | Защищенный метод. Вызывает функцию из конструктора, если ее передали, и записывает сообщение через `CEventLog::Add` |

### Унаследованные методы {#inherited-methods}

Методы [log](../logger/log.md), [setLevel](../logger/set-level.md), [setFormatter](../logger/set-formatter.md) и методы PSR-3 `error`, `warning`, `info` и другие работают как в классе [Logger](../logger/index.md#methods).

## Смотрите также

- [Logger](../logger/index.md)
- [FileLogger](../file-logger/index.md)
- [LoggerFactory](../logger-factory/index.md)
- [Логгеры](../../../../advanced/logger.md)
