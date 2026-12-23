---
title: Удалить элемент Toolbar::removeItem
description: Метод Toolbar::removeItem удаляет элемент панели свернутых слайдеров по типу и идентификатору объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Toolbar::removeItem` удаляет элемент панели из базы данных. Вызывайте его, например, после удаления объекта, на который ведет ссылка.

Сигнатура метода в классе `Bitrix\Main\SidePanel\Toolbar`:

```php
public function removeItem(string $entityType, string $entityId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| entityType\* | `string` | Задает тип объекта. Регистр букв не влияет на поиск |
| entityId\* | `string` | Задает идентификатор объекта. Регистр букв не влияет на поиск |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Если элемента нет, метод не сообщает об этом. Чтобы проверить результат, вызовите метод [getItem](get-item.md) — он читает базу данных без кеша.
- При каждом вызове метод сбрасывает [кеш элементов](index.md#cache), даже если элемента не было.
- Метод удаляет элемент только из этой панели. У других пользователей и в других контекстах элемент остается.
- Метод не проверяет права. Подробнее — в разделе [Права доступа](index.md#access).

## Примеры

**Пример.** Код добавляет два элемента, удаляет один и выводит идентификатор оставшегося. В конце код удаляет элементы и запись панели:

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

    $toolbar->removeItem('unit', '15');

    foreach ($toolbar->getItems() as $item)
    {
        echo $item->getEntityId();
    }
}
finally
{
    // Удаляем элементы, запись панели и ее кеш
    $toolbar->removeAll();
    ToolbarTable::delete($toolbar->getId());
    $toolbar->clearToolbarCache();
}
```

Код выведет `16`.

## Смотрите также

- [Toolbar::removeAll](remove-all.md)
- [Toolbar::getItem](get-item.md)
