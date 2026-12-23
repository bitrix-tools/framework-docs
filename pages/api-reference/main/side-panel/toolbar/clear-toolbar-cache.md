---
title: Сбросить кеш панели Toolbar::clearToolbarCache
description: Метод Toolbar::clearToolbarCache сбрасывает кеш, из которого метод get читает панель свернутых слайдеров.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Toolbar::clearToolbarCache` сбрасывает кеш, из которого методы [get](get.md) и [getOrCreate](get-or-create.md) читают панель. Вызов равносилен коду `clearCache('toolbar')`.

Вызывайте метод после того, как изменили или удалили запись панели через ORM-класс `ToolbarTable`. Методы `getOrCreate`, `collapse` и `expand` сбрасывают кеш сами.

Сигнатура метода в классе `Bitrix\Main\SidePanel\Toolbar`:

```php
public function clearToolbarCache(): void
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод не сбрасывает кеш элементов. Чтобы сбросить его, вызовите метод [clearItemsCache](clear-items-cache.md).
- Метод не обновляет сам объект `Toolbar`. Чтобы прочитать новое состояние, вызовите [get](get.md).

## Примеры

**Пример.** Код удаляет запись панели через ORM-класс `ToolbarTable`. Метод `get` возвращает удаленную панель, пока код не сбросит кеш:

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
    // Метод get сохраняет панель в кеш
    Toolbar::get('demo_api_units', $userId);
}
finally
{
    ToolbarTable::delete($toolbar->getId());
}

var_dump(Toolbar::get('demo_api_units', $userId) === null);

$toolbar->clearToolbarCache();
var_dump(Toolbar::get('demo_api_units', $userId) === null);
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [Toolbar::clearItemsCache](clear-items-cache.md)
- [Кеш и запись в базу данных](index.md#cache)
- [Удалить панель](index.md#delete)
