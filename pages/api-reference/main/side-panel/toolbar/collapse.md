---
title: Свернуть панель Toolbar::collapse
description: Метод Toolbar::collapse сворачивает панель свернутых слайдеров и сохраняет ее состояние в базе данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Toolbar::collapse` сворачивает панель и сохраняет ее состояние в базе данных. Метод [expand](expand.md) выполняет обратное действие.

Сигнатура метода в классе `Bitrix\Main\SidePanel\Toolbar`:

```php
public function collapse(): void
```

## Возвращаемое значение

Метод ничего не возвращает. Он меняет и сам объект, поэтому метод [isCollapsed](is-collapsed.md) сразу возвращает новое состояние.

## Особенности

- Метод не сообщает, удалось ли сохранить состояние. Если важен результат, сбросьте кеш методом [clearToolbarCache](clear-toolbar-cache.md) и прочитайте панель методом [get](get.md).
- Если в объекте панель уже свернута, метод ничего не записывает в базу данных. Состояние в базе данных могло измениться после того, как код получил объект, поэтому перед вызовом получите новый объект методом [get](get.md).
- Метод сбрасывает кеш панели до записи. Если параллельный запрос успеет прочитать панель между сбросом и записью, в кеше до часа останется прежнее состояние. Чтобы исключить это, после `collapse` вызовите метод [clearToolbarCache](clear-toolbar-cache.md).
- Страница, которую пользователь уже открыл, не изменится. Компонент выведет новое состояние при следующей загрузке страницы.

## Примеры

**Пример.** Код разворачивает панель, сворачивает ее и читает состояние через новый объект. В конце код удаляет элементы и запись панели:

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
    $toolbar->expand();
    var_dump(Toolbar::get('demo_api_units', $userId)->isCollapsed());

    $toolbar->collapse();
    var_dump(Toolbar::get('demo_api_units', $userId)->isCollapsed());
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
bool(false)
bool(true)
```

## Смотрите также

- [Toolbar::expand](expand.md)
- [Toolbar::isCollapsed](is-collapsed.md)
