---
title: Удалить все элементы Toolbar::removeAll
description: Метод Toolbar::removeAll удаляет все элементы панели свернутых слайдеров. Сама панель остается в базе данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Toolbar::removeAll` удаляет все элементы панели, в том числе те, которые не вошли в результат [getItems](get-items.md). Сама панель и ее состояние остаются.

Сигнатура метода в классе `Bitrix\Main\SidePanel\Toolbar`:

```php
public function removeAll()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод удаляет записи одним запросом по идентификатору панели. ORM не вызывает события удаления для отдельных элементов.
- После удаления метод сбрасывает [кеш элементов](index.md#cache).
- Чтобы удалить и запись панели, выполните шаги из раздела [Удалить панель](index.md#delete).
- Метод не проверяет права. Подробнее — в разделе [Права доступа](index.md#access).

## Примеры

**Пример.** Код добавляет элементы, удаляет их и проверяет, что панель осталась. В конце код удаляет элементы и запись панели:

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

    $toolbar->removeAll();

    echo count($toolbar->getItems()) . PHP_EOL;
    var_dump(Toolbar::get('demo_api_units', $userId) !== null);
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
0
bool(true)
```

## Смотрите также

- [Toolbar::removeItem](remove-item.md)
- [Удалить панель](index.md#delete)
