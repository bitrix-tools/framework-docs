---
title: HighloadBlockRightsTable — ORM-класс прав на Highload-блоки
description: Класс Bitrix\Highloadblock\HighloadBlockRightsTable связывает Highload-блок, код доступа и уровень доступа и возвращает операции, разрешенные пользователю.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Highloadblock`

**Модуль:** `highloadblock` — подключите методом `Loader::includeModule('highloadblock')`

{% endnote %}

## Когда использовать

Класс `HighloadBlockRightsTable` хранит правила доступа к блокам. Одно правило дает уровень доступа пользователю, группе или другому получателю. Получателя задает код доступа, например `G5` — группа пользователей с `ID` 5.

- Чтобы узнать, что разрешено текущему пользователю, вызовите метод [getOperationsName](get-operations-name.md).
- Чтобы выдать или отозвать права, добавьте или удалите запись класса.

ORM-классы записей эти правила не применяют, проверку выполняет код проекта. Пример проверки перед изменением записи приведен в разделе [Проверить права доступа](../../../modules/highloadblocks/events.md#check-access-permissions).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getOperationsName](get-operations-name.md) | Возвращает операции, разрешенные текущему пользователю | |

## Поля {#fields}

| Поле | Тип | Описание |
| --- | --- | --- |
| `ID` | `IntegerField` | Идентификатор правила. Первичный ключ, значение назначается автоматически |
| `HL_ID` | `IntegerField` | Идентификатор блока. Обязательное поле |
| `TASK_ID` | `IntegerField` | Идентификатор уровня доступа из [TaskTable](../../main/task-table/index.md). Обязательное поле |
| `ACCESS_CODE` | `StringField` | Код доступа, например `U1` для пользователя или `G5` для группы. До 50 символов. Обязательное поле |
| `USER_ACCESS` | `Reference` | Связь с [UserAccessTable](../../main/user-access-table/index.md) по коду доступа |
| `TASK_OPERATION` | `Reference` | Связь с [TaskOperationTable](../../main/task-operation-table/index.md) по уровню доступа |

### Уровни доступа модуля {#tasks}

Идентификатор уровня зависит от установки, поэтому ищите его по имени.

| Имя уровня | Операции |
| --- | --- |
| `hblock_denied` | Нет операций |
| `hblock_read` | `hl_element_read` |
| `hblock_write` | `hl_element_write`, `hl_element_delete` |

Уровень `hblock_write` не содержит операцию чтения. Если код проверяет `hl_element_read`, добавьте еще одно правило с уровнем `hblock_read`.

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../main/orm/data/data-manager/index.md), методы выборки и записи работают как в базовом классе.

## Примеры

**Пример.** Код разрешает группе пользователей с `ID` 5 читать записи блока `Units`. Замените код `G5` на код своей группы:

```php
<?php
use Bitrix\Highloadblock\HighloadBlockRightsTable;
use Bitrix\Highloadblock\HighloadBlockTable;
use Bitrix\Main\Loader;
use Bitrix\Main\TaskTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('highloadblock');

$block = HighloadBlockTable::resolveHighloadblock('Units');
$task = TaskTable::getRow([
    'select' => ['ID'],
    'filter' => ['=MODULE_ID' => 'highloadblock', '=NAME' => 'hblock_read'],
]);

if ($block === null || $task === null)
{
    throw new RuntimeException('Не найден блок или уровень доступа');
}

$rule = [
    'HL_ID' => (int)$block['ID'],
    'TASK_ID' => (int)$task['ID'],
    'ACCESS_CODE' => 'G5',
];

$existingRule = HighloadBlockRightsTable::getRow([
    'select' => ['ID'],
    'filter' => [
        '=HL_ID' => $rule['HL_ID'],
        '=TASK_ID' => $rule['TASK_ID'],
        '=ACCESS_CODE' => $rule['ACCESS_CODE'],
    ],
]);

if ($existingRule !== null)
{
    echo 'Правило уже есть';
}
else
{
    $result = HighloadBlockRightsTable::add($rule);

    echo $result->isSuccess() ? 'Правило добавлено' : implode(PHP_EOL, $result->getErrorMessages());
}
```

## Смотрите также

- [Права доступа](../../../security/access-control.md)
- [HighloadBlockTable](../highload-block-table/index.md)
