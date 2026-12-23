---
title: Проверить, свернута ли панель Toolbar::isCollapsed
description: Метод Toolbar::isCollapsed проверяет состояние панели свернутых слайдеров — свернута она или развернута.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Toolbar::isCollapsed` проверяет состояние самой панели, а не отдельных слайдеров.

Сигнатура метода в классе `Bitrix\Main\SidePanel\Toolbar`:

```php
public function isCollapsed(): bool
```

## Возвращаемое значение

Метод возвращает:

- `true`, если панель свернута,
- `false`, если панель развернута.

Новая панель свернута.

## Особенности

Метод возвращает состояние из объекта и не обращается к базе данных. Если другой запрос изменил панель, получите новый объект методом [get](get.md).

## Примеры

**Пример.** Код проверяет состояние новой панели, разворачивает ее и проверяет состояние еще раз. В конце код удаляет элементы и запись панели:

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
    var_dump($toolbar->isCollapsed());

    $toolbar->expand();
    var_dump($toolbar->isCollapsed());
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
bool(true)
bool(false)
```

## Смотрите также

- [Toolbar::collapse](collapse.md)
- [Toolbar::expand](expand.md)
