---
title: Сбросить кеш элементов Toolbar::clearItemsCache
description: Метод Toolbar::clearItemsCache сбрасывает кеш, из которого метод getItems читает элементы панели свернутых слайдеров.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Toolbar::clearItemsCache` сбрасывает кеш, из которого метод [getItems](get-items.md) читает элементы. Вызов равносилен коду `clearCache('items')`.

Вызывайте метод после того, как изменили элементы через ORM-класс `ToolbarItemTable` или объект `EO_ToolbarItem`. Методы `createOrUpdateItem`, `removeItem` и `removeAll` сбрасывают кеш сами.

Сигнатура метода в классе `Bitrix\Main\SidePanel\Toolbar`:

```php
public function clearItemsCache(): void
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод не сбрасывает кеш самой панели. Чтобы сбросить его, вызовите метод [clearToolbarCache](clear-toolbar-cache.md).

## Примеры

**Пример.** Код меняет название элемента через ORM-класс `ToolbarItemTable`. Метод `getItems` возвращает новое название только после сброса кеша. В конце код удаляет элементы и запись панели:

```php
<?php
use Bitrix\Main\SidePanel\Toolbar;
use Bitrix\Main\SidePanel\ToolbarItemTable;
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

    // Метод getItems сохраняет элементы в кеш
    $toolbar->getItems();

    // Меняем название в обход класса Toolbar
    $itemId = $toolbar->getItem('unit', '15')->getId();
    ToolbarItemTable::update($itemId, ['TITLE' => 'Сантиметр']);

    echo implode($toolbar->getItems()->getTitleList()) . PHP_EOL;

    $toolbar->clearItemsCache();
    echo implode($toolbar->getItems()->getTitleList());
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
Метр
Сантиметр
```

## Смотрите также

- [Toolbar::getItems](get-items.md)
- [Toolbar::clearToolbarCache](clear-toolbar-cache.md)
- [Кеш и запись в базу данных](index.md#cache)
