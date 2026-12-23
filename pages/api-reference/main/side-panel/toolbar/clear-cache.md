---
title: Сбросить кеш по префиксу Toolbar::clearCache
description: Метод Toolbar::clearCache сбрасывает кеш панели свернутых слайдеров с указанным префиксом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Toolbar::clearCache` сбрасывает один кеш панели. Для кешей самого класса есть методы без параметров — [clearToolbarCache](clear-toolbar-cache.md) и [clearItemsCache](clear-items-cache.md).

Сигнатура метода в классе `Bitrix\Main\SidePanel\Toolbar`:

```php
public function clearCache(string $prefix)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| prefix\* | `string` | Задает вид данных — `toolbar` для панели или `items` для элементов |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод сбрасывает кеш только этой панели. Кеш других контекстов и пользователей остается.
- Метод не проверяет префикс. Если кеша с таким префиксом нет, ничего не происходит.
- Записи в базе данных остаются без изменений.

## Примеры

**Пример.** Код меняет элемент через ORM-класс `ToolbarItemTable`. Метод `getItems` возвращает прежнее название, пока код не сбросит кеш элементов. В конце код удаляет элементы и запись панели:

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

    $toolbar->clearCache('items');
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

- [Toolbar::clearToolbarCache](clear-toolbar-cache.md)
- [Toolbar::clearItemsCache](clear-items-cache.md)
- [Toolbar::getCacheId](get-cache-id.md)
