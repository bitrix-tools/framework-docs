---
title: Получить контекст панели Toolbar::getContext
description: Метод Toolbar::getContext возвращает контекст панели свернутых слайдеров в нижнем регистре.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Toolbar::getContext` возвращает контекст панели — строку, которая отличает ее от других панелей пользователя.

Сигнатура метода в классе `Bitrix\Main\SidePanel\Toolbar`:

```php
public function getContext(): string
```

## Возвращаемое значение

Метод возвращает контекст в нижнем регистре. Значение может отличаться от строки, которую передали в метод [get](get.md) или [getOrCreate](get-or-create.md).

## Примеры

**Пример.** Код создает панель с прописными буквами в контексте и выводит сохраненное значение. В конце код удаляет элементы и запись панели:

```php
<?php
use Bitrix\Main\SidePanel\Toolbar;
use Bitrix\Main\SidePanel\ToolbarTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

// Идентификатор существующего пользователя
$userId = 1;

$toolbar = Toolbar::getOrCreate('Demo_API_Units', $userId);

try
{
    echo $toolbar->getContext();
}
finally
{
    // Удаляем элементы, запись панели и ее кеш
    $toolbar->removeAll();
    ToolbarTable::delete($toolbar->getId());
    $toolbar->clearToolbarCache();
}
```

Код выведет `demo_api_units`.

## Смотрите также

- [Toolbar::getUserId](get-user-id.md)
- [Контекст и пользователь](index.md#context)
