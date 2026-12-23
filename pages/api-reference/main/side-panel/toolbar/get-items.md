---
title: Получить последние элементы Toolbar::getItems
description: Метод Toolbar::getItems возвращает до 100 элементов панели свернутых слайдеров, начиная с последнего использованного.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Toolbar::getItems` возвращает элементы панели. Первым стоит элемент, который использовали последним.

Сигнатура метода в классе `Bitrix\Main\SidePanel\Toolbar`:

```php
public function getItems(): EO_ToolbarItem_Collection
```

## Возвращаемое значение

Метод возвращает [коллекцию объектов ORM](../../orm/objectify/collection/index.md) — не больше 100 элементов. Если в панели нет элементов, коллекция пустая.

## Особенности

- Метод кеширует результат на 3600 секунд. Методы `createOrUpdateItem`, `removeItem` и `removeAll` сбрасывают этот кеш. После изменений через ORM-класс `ToolbarItemTable` сбросьте кеш методом [clearItemsCache](clear-items-cache.md).
- Если в панели больше 100 элементов, метод возвращает 100 элементов, которые использовали последними. Остальные остаются в базе данных. Чтобы найти такой элемент, вызовите [getItem](get-item.md).
- Класс хранит дату использования с точностью до секунды. Порядок элементов с одинаковой датой не определен.
- При выводе в HTML экранируйте названия функцией `htmlspecialcharsbx`.

## Примеры

**Пример.** Код добавляет два элемента и выводит их количество и названия. В конце код удаляет элементы и запись панели:

```php
<?php
use Bitrix\Main\SidePanel\Toolbar;
use Bitrix\Main\SidePanel\ToolbarTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

// Идентификатор существующего пользователя
$userId = 1;

$toolbar = Toolbar::getOrCreate('demo_api_units', $userId);

try
{
    $toolbar->createOrUpdateItem([
        'entityType' => 'unit',
        'entityId' => '15',
        'title' => 'Метр',
        'url' => '/units/15/',
    ]);
    $toolbar->createOrUpdateItem([
        'entityType' => 'unit',
        'entityId' => '16',
        'title' => 'Килограмм',
        'url' => '/units/16/',
    ]);

    $items = $toolbar->getItems();
    echo count($items) . PHP_EOL;

    $titles = $items->getTitleList();
    sort($titles);
    echo htmlspecialcharsbx(implode(', ', $titles));
}
finally
{
    // Удаляем элементы, запись панели и ее кеш
    $toolbar->removeAll();
    ToolbarTable::delete($toolbar->getId());
    $toolbar->clearToolbarCache();
}
```

Код выведет:

```text
2
Килограмм, Метр
```

## Смотрите также

- [Toolbar::getItem](get-item.md)
- [Toolbar::createOrUpdateItem](create-or-update-item.md)
- [Кеш и запись в базу данных](index.md#cache)
