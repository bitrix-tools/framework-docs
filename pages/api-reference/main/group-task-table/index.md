---
title: GroupTaskTable — ORM-класс уровней доступа групп пользователей
description: Класс Bitrix\Main\GroupTaskTable читает через ORM привязки групп пользователей к уровням доступа модулей.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `GroupTaskTable` — ORM-класс привязок групп пользователей к уровням доступа. Одна запись — один уровень доступа, который назначен одной группе. Уровень доступа — именованный набор операций модуля. ORM-класс [Bitrix\Main\TaskTable](../task-table/index.md) хранит уровни доступа. Подробнее — в разделе [Уровни доступа](../../../security/access-control.md#access-levels) статьи о правах доступа.

Методы `getList`, `query` и другие методы выборки [DataManager](../orm/data/data-manager/index.md) читают привязки, например уровни доступа группы вместе с модулем уровня через связь `TASK`. ORM-класс [Bitrix\Main\TaskOperationTable](../task-operation-table/index.md) хранит операции уровня, а [OperationTable](../operation-table/index.md) — сами операции.

Чтобы назначить или прочитать уровни группы, используйте методы классического API:

- `CGroup::SetTasks` заменяет уровни группы. Метод не удаляет привязки с непустым `EXTERNAL_ID`. Если включена настройка `event_log_module_access` главного модуля, метод записывает изменение в журнал событий.
- `CGroup::GetTasks` возвращает уровни группы по модулям. Если параметр `onlyMainTasks` равен `false`, метод возвращает привязки с непустым `EXTERNAL_ID` отдельным массивом.
- `CGroup::SetTasksForModule` и `CGroup::GetTasksForModule` записывают и читают уровни всех групп для одного модуля.
- `CGroup::SetModulePermission` и `CGroup::GetModulePermission` записывают и читают уровень группы для одного модуля.

Методы записи `GroupTaskTable` не пишут в журнал событий. Метод `CModule::UnInstallTasks` удаляет привязки к уровням модуля, когда модуль удаляют.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [validateExternalId](validate-external-id.md) | Возвращает валидаторы поля `EXTERNAL_ID` | |

## Поля {#fields}

### Основные поля

| Поле | Тип | Обязательное | Описание |
| --- | --- | --- | --- |
| `GROUP_ID` | `IntegerField` | нет | Идентификатор группы пользователей. Часть первичного ключа |
| `TASK_ID` | `IntegerField` | нет | Идентификатор уровня доступа. Часть первичного ключа |
| `EXTERNAL_ID` | `StringField` | нет | Внешний идентификатор привязки. Метод `CGroup::SetTasks` записывает пустое значение. До 50 символов |

Первичный ключ составной — из полей `GROUP_ID` и `TASK_ID`. ORM не отмечает поля класса обязательными и не проверяет их заполнение.

### Связи

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `GROUP` | [Bitrix\Main\GroupTable](../group-table/index.md) | Группа с идентификатором из `GROUP_ID`, соединение `LEFT JOIN` |
| `TASK` | [Bitrix\Main\TaskTable](../task-table/index.md) | Уровень доступа с идентификатором из `TASK_ID`, соединение `LEFT JOIN` |

**Пример.** Код создает неактивную группу `demo_api_group` и уровень доступа `demo_api_task`, назначает уровень группе и читает привязку вместе с полями уровня через связь `TASK`. Пример не меняет права существующих групп. Блок `finally` удаляет привязку, уровень и группу:

```php
<?php
use Bitrix\Main\GroupTable;
use Bitrix\Main\GroupTaskTable;
use Bitrix\Main\TaskTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$groupId = 0;
$taskId = 0;

try
{
    $groupId = GroupTable::add([
        'NAME' => 'demo_api_group',
        'STRING_ID' => 'demo_api_group',
        'ACTIVE' => 'N',
    ])->getId();

    $taskId = TaskTable::add([
        'NAME' => 'demo_api_task',
        'MODULE_ID' => 'main',
        'SYS' => 'N',
        'BINDING' => 'module',
    ])->getId();

    GroupTaskTable::add([
        'GROUP_ID' => $groupId,
        'TASK_ID' => $taskId,
        'EXTERNAL_ID' => 'demo_api_binding',
    ]);

    $binding = GroupTaskTable::getRow([
        'select' => [
            'EXTERNAL_ID',
            'TASK_NAME' => 'TASK.NAME',
            'TASK_MODULE_ID' => 'TASK.MODULE_ID',
        ],
        'filter' => [
            '=GROUP_ID' => $groupId,
            '=TASK_ID' => $taskId,
        ],
    ]);

    echo $binding['TASK_NAME'] . ' ' . $binding['TASK_MODULE_ID'] . ' ' . $binding['EXTERNAL_ID'];
}
finally
{
    if ($taskId > 0)
    {
        GroupTaskTable::deleteByFilter(['=TASK_ID' => $taskId]);
        TaskTable::delete($taskId);
    }

    if ($groupId > 0)
    {
        GroupTable::delete($groupId);
    }
}
```

Код выведет `demo_api_task main demo_api_binding`.

## Методы трейтов {#trait-methods}

| Метод | Трейт | Описание |
| --- | --- | --- |
| [deleteByFilter](../orm/data/internal/delete-by-filter-trait/delete-by-filter.md) | [DeleteByFilterTrait](../orm/data/internal/delete-by-filter-trait/index.md) | Удаляет привязки, которые подходят под фильтр, одним запросом |

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../orm/data/data-manager/index.md).

### Унаследованные методы {#inherited-methods}

Методы выборки `getList`, `getByPrimary`, `getRow`, `getCount`, `query` и методы записи `add`, `update`, `delete` работают как в классе [DataManager](../orm/data/data-manager/index.md).

## Смотрите также

- [OperationTable](../operation-table/index.md)
- [UserGroupTable](../user-group-table/index.md)
- [Права доступа](../../../security/access-control.md)
