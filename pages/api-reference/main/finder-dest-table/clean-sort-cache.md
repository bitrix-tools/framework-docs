---
title: Очистить кеш сортировки последних получателей FinderDestTable::cleanSortCache
description: Метод FinderDestTable::cleanSortCache удаляет кеш, в котором хранится отсортированный список последних получателей пользователя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FinderDestTable::cleanSortCache` удаляет кеш списка последних получателей пользователя. Метод `Bitrix\Main\UI\Selector\Entities::getLastSort` строит этот список из записей класса и кеширует его. Старый диалог выбора `main.ui.selector` опирается на этот метод.

Сигнатура метода в классе `Bitrix\Main\FinderDestTable`:

```php
public static function cleanSortCache(int $userId): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int` | Задает идентификатор пользователя, чей кеш нужно удалить |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод удаляет каталог кеша `/ui_selector/dest_sort/<две буквы md5>/<идентификатор>` методом `CPHPCache::CleanDir`. Метод `Bitrix\Main\UI\Selector\Entities::getCacheDir` строит путь к каталогу.
- Если передать `0` или отрицательное число, метод удаляет кеш текущего авторизованного пользователя. Если пользователь не авторизован, метод удаляет каталог пользователя с идентификатором `0`.
- Метод `merge` сам вызывает `cleanSortCache` после записи кода. Методы `add`, `update`, `delete` и `deleteByFilter` не очищают кеш. После таких вызовов очистите кеш сами. Без очистки метод `getLastSort` возвращает из кеша прежний список.

## Примеры

**Пример.** Код добавляет пользователю с идентификатором `1` запись группы методом `add`, а не `merge`, и очищает кеш сортировки пользователя. Блок `finally` удаляет запись и снова очищает кеш:

```php
<?php
use Bitrix\Main\FinderDestTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$filter = [
    '=USER_ID' => 1,
    '=CONTEXT' => 'DEMO_API_CONTEXT',
];

try
{
    FinderDestTable::add([
        'USER_ID' => 1,
        'CONTEXT' => 'DEMO_API_CONTEXT',
        'ENTITY_ID' => 'project',
        'ITEM_ID' => '3',
        'ITEM_ID_INT' => 3,
        'PREFIX' => 'SG',
    ]);

    FinderDestTable::cleanSortCache(1);

    echo FinderDestTable::getCount($filter);
}
finally
{
    FinderDestTable::deleteByFilter($filter);
    FinderDestTable::cleanSortCache(1);
}
```

Код выведет `1`.

## Смотрите также

- [FinderDestTable](index.md)
- [FinderDestTable::convertRights](convert-rights.md)
