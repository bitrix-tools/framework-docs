---
title: Получить идентификатор владельца панели Toolbar::getUserId
description: Метод Toolbar::getUserId возвращает идентификатор пользователя, которому принадлежит панель свернутых слайдеров.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Toolbar::getUserId` возвращает идентификатор пользователя, которому принадлежит панель. Сравните его с идентификатором текущего пользователя, если объект панели передал другой код.

Сигнатура метода в классе `Bitrix\Main\SidePanel\Toolbar`:

```php
public function getUserId(): int
```

## Возвращаемое значение

Метод возвращает целое число.

## Примеры

**Пример.** Код создает панель пользователя и выводит идентификатор владельца. В конце код удаляет элементы и запись панели:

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
    echo $toolbar->getUserId();
}
finally
{
    // Удаляем элементы, запись панели и ее кеш
    $toolbar->removeAll();
    ToolbarTable::delete($toolbar->getId());
    $toolbar->clearToolbarCache();
}
```

Код выведет `1`.

## Смотрите также

- [Toolbar::getContext](get-context.md)
- [CurrentUser::getId](../../engine/current-user/get-id.md)
- [Права доступа](index.md#access)
