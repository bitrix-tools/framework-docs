---
title: Получить идентификатор действия удаления RemoveAction::getId
description: Метод Grid\Panel\Action\RemoveAction::getId возвращает идентификатор remove. Кнопка «Удалить» отправляет delete, поэтому наследник переопределяет метод.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RemoveAction::getId` возвращает идентификатор действия удаления — `remove`. Панель [Panel](../../panel/index.md) сравнивает идентификатор действия с идентификатором из запроса.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Action\RemoveAction`:

```php
public static function getId(): string
```

## Возвращаемое значение

Метод возвращает строку `remove`.

## Особенности

Кнопка «Удалить» из метода [getControl](get-control.md) вызывает в браузере `Grid.removeSelected()`. Эта функция отправляет идентификатор действия `delete` в параметре POST `action_button_<идентификатор грида>`, а не `remove`. Панель не находит действие с идентификатором `delete` и не вызывает `processRequest` действия удаления. Вместо него панель вызывает групповое действие [GroupAction](../group-action/index.md), если оно есть. Групповое действие тоже ничего не делает, потому что в запросе кнопки нет параметра `controls`. Панель возвращает `null`.

После этого метод [Grid::processRequest](../../../grid/process-request.md) передает запрос действиям строк. Если у строк есть действие с идентификатором `delete`, срабатывает оно. Иначе строки не удаляются, и ошибки нет.

Если наследник использует стандартную кнопку, переопределите метод, чтобы он возвращал `delete`. Например, так делает класс `Bitrix\Iblock\Grid\Panel\UI\Actions\Item\RemoveActionsItem` модуля `iblock`.

Если наследник заменил кнопку в [getControl](get-control.md) и отправляет запрос своим кодом, метод `getId` должен возвращать тот же идентификатор, который отправляет этот код.

## Примеры

**Пример.** Наследник переопределяет идентификатор, чтобы панель находила действие по запросу кнопки «Удалить». Код выводит идентификаторы базового класса и наследника:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Panel\Action\RemoveAction;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitRemoveAction extends RemoveAction
{
    public static function getId(): string
    {
        return 'delete';
    }

    public function processRequest(HttpRequest $request, bool $isSelectedAllRows, ?Filter $filter): ?Result
    {
        return null;
    }
}

echo RemoveAction::getId() . PHP_EOL;
echo DemoUnitRemoveAction::getId();
```

Код выведет:

```text
remove
delete
```

## Смотрите также

- [RemoveAction::getControl](get-control.md)
- [Snippet::getRemoveButton](../../snippet/get-remove-button.md)
- [Panel::processRequest](../../panel/process-request.md)
- [Action::getId](../action/get-id.md)
