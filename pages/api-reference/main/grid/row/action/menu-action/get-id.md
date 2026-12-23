---
title: Получить идентификатор пункта с меню MenuAction::getId
description: Метод Grid\Row\Action\MenuAction::getId всегда возвращает null — у пункта с вложенным меню в строке грида нет идентификатора.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `MenuAction::getId` возвращает идентификатор действия. У пункта с вложенным меню идентификатора нет, поэтому метод всегда возвращает `null`.

Метод реализует [Action::getId](../action/get-id.md).

Сигнатура метода в классе `Bitrix\Main\Grid\Row\Action\MenuAction`:

```php
final public static function getId(): ?string
```

## Возвращаемое значение

Метод возвращает `null`.

## Особенности

- Метод финальный (`final`) — наследник не может задать пункту с меню свой идентификатор. Идентификаторы есть только у вложенных действий.
- В массиве, который возвращает метод [Rows::getActions](../../rows/get-actions.md), пункт с меню получает ключ `''`. Если таких пунктов или разделителей [SeparatorAction](../separator-action/index.md) несколько, в массив попадает только первый. Ограничение касается только этого массива. В меню строки остаются все пункты.
- Массив `Rows::getActions` не содержит вложенных действий. Чтобы коллекция нашла вложенное действие, выберите способ из раздела [Как обработать вложенное действие](index.md#nested-request).

## Примеры

**Пример.** Код выводит идентификатор пункта с меню:

```php
<?php
use Bitrix\Main\Grid\Row\Action\MenuAction;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoMoreMenuAction extends MenuAction
{
    protected function getText(): string
    {
        return 'More';
    }

    protected function getMenu(): array
    {
        return [];
    }
}

var_dump(DemoMoreMenuAction::getId());
```

Код выведет `NULL`.

## Смотрите также

- [MenuAction::processRequest](process-request.md)
- [Action::getId](../action/get-id.md)
