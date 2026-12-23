---
title: Получить элемент Toolbar::getItem
description: Метод Toolbar::getItem возвращает элемент панели свернутых слайдеров по типу и идентификатору объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Toolbar::getItem` ищет в панели элемент по типу и идентификатору объекта. Регистр букв не влияет на поиск.

Сигнатура метода в классе `Bitrix\Main\SidePanel\Toolbar`:

```php
public function getItem(string $entityType, string $entityId): ?EO_ToolbarItem
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| entityType\* | `string` | Задает тип объекта |
| entityId\* | `string` | Задает идентификатор объекта |

## Возвращаемое значение

Метод возвращает:

- объект ORM `EO_ToolbarItem`, если элемент есть,
- `null`, если элемента нет.

Прочитайте поля объекта методами `getId`, `getEntityType`, `getEntityId`, `getTitle`, `getUrl`, `getCreatedDate` и `getLastUseDate`.

## Особенности

- Метод читает базу данных при каждом вызове и не использует кеш. Если нужны все элементы, вызовите [getItems](get-items.md).
- Если код меняет или удаляет элемент методами самого объекта `EO_ToolbarItem`, класс `Toolbar` не сбрасывает кеш элементов. После таких изменений вызовите [clearItemsCache](clear-items-cache.md).

## Примеры

**Пример.** Код добавляет элемент, находит его и ищет элемент, которого нет. В конце код удаляет элементы и запись панели:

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

    echo $toolbar->getItem('UNIT', '15')->getTitle() . PHP_EOL;
    var_dump($toolbar->getItem('unit', '99'));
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
NULL
```

## Смотрите также

- [Toolbar::getItems](get-items.md)
- [Toolbar::removeItem](remove-item.md)
