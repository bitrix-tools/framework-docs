---
title: OperationTable — ORM-класс операций модулей
description: Класс Bitrix\Main\OperationTable читает через ORM операции модулей — отдельные разрешения, из которых модули собирают уровни доступа.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `OperationTable` — ORM-класс операций модулей. Операция — отдельное разрешение модуля, например `edit_groups` у главного модуля. Модуль объявляет операции и объединяет их в уровни доступа. Подробнее — в разделе [Уровни доступа](../../../security/access-control.md#access-levels) статьи о правах доступа.

Методы `getList`, `query` и другие методы выборки [DataManager](../orm/data/data-manager/index.md) читают операции, например чтобы узнать, объявил ли модуль операцию. ORM-класс [Bitrix\Main\TaskTable](../task-table/index.md) хранит уровни доступа, ORM-класс [Bitrix\Main\TaskOperationTable](../task-operation-table/index.md) — состав операций уровня, [GroupTaskTable](../group-task-table/index.md) — уровни групп пользователей.

Классический API добавляет и удаляет операции. Метод `CTask::AddFromArray` добавляет операции модуля при установке, если их еще нет. Метод `CModule::UnInstallTasks` удаляет операции модуля вместе с его уровнями доступа. Классические методы `COperation::GetList` и `CTask::GetOperations` тоже читают операции. Методы `COperation::GetLangTitle` и `COperation::GetLangDescription` возвращают название и описание операции на языке интерфейса.

Чтобы проверить, разрешена ли операция пользователю, вызовите метод `CUser::CanDoOperation`. Подробнее — в разделе [Проверить статус администратора и операцию](../../../security/access-control.md#check-admin-operation).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [validateName](validate-name.md) | Возвращает валидаторы поля `NAME` | |
| [validateModuleId](validate-module-id.md) | Возвращает валидаторы поля `MODULE_ID` | |
| [validateDescription](validate-description.md) | Возвращает валидаторы поля `DESCRIPTION` | |
| [validateBinding](validate-binding.md) | Возвращает валидаторы поля `BINDING` | |

## Поля {#fields}

| Поле | Тип | Обязательное | Описание |
| --- | --- | --- | --- |
| `ID` | `IntegerField` | нет | Идентификатор операции, первичный ключ. База данных заполняет его сама |
| `NAME` | `StringField` | да | Имя операции, например `edit_groups`. До 50 символов |
| `MODULE_ID` | `StringField` | да | Идентификатор модуля, который объявил операцию, например `main`. До 50 символов |
| `DESCRIPTION` | `StringField` | нет | Описание операции. До 255 символов |
| `BINDING` | `StringField` | нет | Тип объекта, к которому относится операция, например `module` или `file`. До 50 символов |

Отметка «да» в колонке «Обязательное» значит, что ORM проверяет заполнение поля при записи через [add](../orm/data/data-manager/add.md) и при проверке через [checkFields](../orm/data/data-manager/check-fields.md). У класса нет связей с другими ORM-классами. Класс [TaskOperationTable](../task-operation-table/index.md) объявляет связь `OPERATION` с этим классом и так связывает операции с уровнями доступа.

**Пример.** Код проверяет, объявил ли главный модуль операцию `edit_groups`, и выводит тип объекта операции:

```php
<?php
use Bitrix\Main\OperationTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$operation = OperationTable::getRow([
    'select' => ['ID', 'BINDING'],
    'filter' => [
        '=MODULE_ID' => 'main',
        '=NAME' => 'edit_groups',
    ],
]);

echo $operation ? $operation['BINDING'] : 'нет операции';
```

Код выведет `module`.

## Методы трейтов {#trait-methods}

| Метод | Трейт | Описание |
| --- | --- | --- |
| [deleteByFilter](../orm/data/internal/delete-by-filter-trait/delete-by-filter.md) | [DeleteByFilterTrait](../orm/data/internal/delete-by-filter-trait/index.md) | Удаляет операции, которые подходят под фильтр, одним запросом |

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../orm/data/data-manager/index.md).

### Унаследованные методы {#inherited-methods}

Методы выборки `getList`, `getById`, `getByPrimary`, `getRow`, `getCount`, `query` и методы записи `add`, `update`, `delete` работают как в классе [DataManager](../orm/data/data-manager/index.md).

## Смотрите также

- [GroupTaskTable](../group-task-table/index.md)
- [Права доступа](../../../security/access-control.md)
- [DataManager::getList](../orm/data/data-manager/get-list.md)
