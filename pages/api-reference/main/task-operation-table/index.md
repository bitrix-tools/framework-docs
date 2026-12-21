---
title: TaskOperationTable — ORM-класс операций уровня доступа
description: Класс Bitrix\Main\TaskOperationTable читает через ORM связи «уровень доступа — операция» и определяет, какие действия разрешает уровень.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `TaskOperationTable` — ORM-класс связей между уровнями доступа и операциями. Одна запись означает, что уровень разрешает одну операцию модуля. Что такое уровень доступа и операция, описано в разделе [Кому назначают права](../../../security/access-control.md#groups) статьи «Права доступа».

Методы выборки [DataManager](../orm/data/data-manager/index.md) читают состав уровня, когда нужно показать, какие действия он разрешает, или проверить отдельную операцию. Метод `CTask::GetOperations` возвращает идентификаторы или коды операций уровня через этот класс.

Состав уровня меняют методом `CTask::SetOperations` классического API. Он заменяет все связи уровня, сбрасывает кеш операций и, если состав изменился, пишет запись в журнал событий при включенной опции `event_log_task` и отправляет событие `OnTaskOperationsChanged`. Методы записи `TaskOperationTable` меняют только связи: запись в журнал событий и событие `OnTaskOperationsChanged` при этом не выполняются. Поэтому состав уровня меняют через `CTask::SetOperations`.

## Поля

| Поле | Тип | Описание |
| --- | --- | --- |
| `TASK_ID` | `IntegerField` | Идентификатор уровня доступа. Часть первичного ключа |
| `OPERATION_ID` | `IntegerField` | Идентификатор операции. Часть первичного ключа |

Первичный ключ составной — из полей `TASK_ID` и `OPERATION_ID`. Одна пара значений встречается в таблице один раз.

## Связи

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `TASK` | [Bitrix\Main\TaskTable](../task-table/index.md) | Уровень доступа с идентификатором из `TASK_ID`, соединение по полю `ID` |
| `OPERATION` | `Bitrix\Main\OperationTable` | Операция с идентификатором из `OPERATION_ID`, соединение по полю `ID` |

Класс `OperationTable` описывает операции модулей. У него есть поля `ID`, `NAME` — код операции до 50 символов, `MODULE_ID` — идентификатор модуля до 50 символов, `DESCRIPTION` — описание до 255 символов, `BINDING` — привязка операции до 50 символов. Поля `NAME` и `MODULE_ID` обязательные.

## Методы трейтов

Класс подключает трейт [DeleteByFilterTrait](../orm/data/internal/delete-by-filter-trait/index.md), он добавляет метод записи:

| Метод | Трейт | Описание |
| --- | --- | --- |
| [deleteByFilter](../orm/data/internal/delete-by-filter-trait/delete-by-filter.md) | [DeleteByFilterTrait](../orm/data/internal/delete-by-filter-trait/index.md) | Удаляет связи, которые подходят под фильтр, одним запросом |

На методе `deleteByFilter` построен метод `CTask::SetOperations`. Он удаляет все связи уровня одним запросом и записывает новый состав.

## Наследование

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../orm/data/data-manager/index.md). Кроме описания таблицы в `getTableName` и `getMap`, класс не объявляет своих методов.

### Унаследованные методы

Методы выборки `getList`, `getByPrimary`, `getRow`, `getCount`, `query` и методы записи `add`, `update`, `delete` работают как в классе [DataManager](../orm/data/data-manager/index.md).

## Примеры

**Пример.** Код выводит операции уровня `main_view_all_settings` модуля `main` через связи с уровнями и операциями:

```php
<?php
use Bitrix\Main\TaskOperationTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$rows =
    TaskOperationTable::query()
        ->setSelect([
            'TASK_NAME' => 'TASK.NAME',
            'TASK_LETTER' => 'TASK.LETTER',
            'OPERATION_NAME' => 'OPERATION.NAME',
        ])
        ->where('TASK.MODULE_ID', 'main')
        ->where('TASK.NAME', 'main_view_all_settings')
        ->setOrder(['OPERATION_NAME' => 'ASC'])
        ->fetchAll()
;

foreach ($rows as $row)
{
    echo $row['TASK_LETTER'] . ' ' . $row['TASK_NAME'] . ' - ' . $row['OPERATION_NAME'] . PHP_EOL;
}
```

Например:

```text
R main_view_all_settings - view_all_users
R main_view_all_settings - view_groups
R main_view_all_settings - view_other_settings
R main_view_all_settings - view_own_profile
R main_view_all_settings - view_tasks
```

## Смотрите также

- [TaskTable](../task-table/index.md)
- [Права на модули](../../../security/access-control.md#module-permissions)
- [Уровни доступа](../../../security/access-control.md#access-levels)
