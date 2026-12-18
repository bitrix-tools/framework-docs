---
title: Получить идентификатор действия редактирования EditAction::getId
description: Метод Grid\Panel\Action\EditAction::getId возвращает идентификатор edit — его отправляет кнопка «Сохранить» в режиме редактирования строк грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EditAction::getId` возвращает идентификатор действия редактирования — `edit`. Панель [Panel](../../panel/index.md) сравнивает его с идентификатором действия из запроса.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Action\EditAction`:

```php
public static function getId(): string
```

## Возвращаемое значение

Метод возвращает строку `edit`.

## Особенности

Кнопка «Сохранить» в режиме редактирования отправляет идентификатор `edit` в параметре POST `action_button_<идентификатор грида>`. Если наследник вернет другой идентификатор, панель не найдет действие наследника по запросу этой кнопки. Чтобы изменить поведение кнопки, переопределяйте [getControl](get-control.md) и `processRequest`, а не `getId`.

## Примеры

**Пример.** Код реализует действие редактирования и выводит его идентификатор:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Panel\Action\EditAction;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitEditAction extends EditAction
{
    public function processRequest(HttpRequest $request, bool $isSelectedAllRows, ?Filter $filter): ?Result
    {
        return null;
    }
}

echo DemoUnitEditAction::getId();
```

Код выведет `edit`.

## Смотрите также

- [EditAction::getControl](get-control.md)
- [Action::getId](../action/get-id.md)
- [Panel::processRequest](../../panel/process-request.md)
