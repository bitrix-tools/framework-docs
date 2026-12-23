---
title: Получить идентификатор панели Toolbar::getId
description: Метод Toolbar::getId возвращает идентификатор записи панели свернутых слайдеров.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Toolbar::getId` возвращает идентификатор записи панели в базе данных. Идентификатор нужен, чтобы [удалить панель](index.md#delete) или выбрать ее элементы через ORM-класс `ToolbarItemTable`.

Сигнатура метода в классе `Bitrix\Main\SidePanel\Toolbar`:

```php
public function getId(): int
```

## Возвращаемое значение

Метод возвращает целое число.

## Примеры

**Пример.** Код создает панель и проверяет, что у нее есть идентификатор. В конце код удаляет элементы и запись панели:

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
    var_dump($toolbar->getId() > 0);
}
finally
{
    // Удаляем элементы, запись панели и ее кеш
    $toolbar->removeAll();
    ToolbarTable::delete($toolbar->getId());
    $toolbar->clearToolbarCache();
}
```

Код выведет `bool(true)`.

## Смотрите также

- [Toolbar::getContext](get-context.md)
- [Toolbar::getUserId](get-user-id.md)
