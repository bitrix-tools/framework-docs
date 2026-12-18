---
title: Получить кнопку удаления RemoveAction::getControl
description: Метод Grid\Panel\Action\RemoveAction::getControl возвращает описание стандартной кнопки «Удалить» для панели грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RemoveAction::getControl` возвращает описание кнопки «Удалить» для панели грида. Для этого метод вызывает [Snippet::getRemoveButton](../../snippet/get-remove-button.md) у нового объекта `Snippet`.

Кнопка запрашивает подтверждение и отправляет на сервер выбранные строки с идентификатором действия `delete`.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Action\RemoveAction`:

```php
public function getControl(): ?array
```

## Возвращаемое значение

Метод возвращает массив кнопки с идентификатором `grid_remove_button`. Ключи описаны на странице [Snippet::getRemoveButton](../../snippet/get-remove-button.md). Базовый метод не возвращает `null`.

## Особенности

- Кнопка отправляет идентификатор действия `delete`, а метод [getId](get-id.md) возвращает `remove`. Чтобы панель вызвала действие по нажатию кнопки, переопределите `getId`.
- Чтобы скрыть кнопку, например от пользователя без права удалять записи, переопределите метод и верните `null`. Провайдер действий не добавляет элемент на панель.

## Примеры

**Пример.** Действие показывает кнопку только пользователю с правом удалять записи. Код создает действие для пользователя без права и с правом:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Panel\Action\RemoveAction;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitRemoveAction extends RemoveAction
{
    private bool $canDelete;

    public function __construct(bool $canDelete)
    {
        $this->canDelete = $canDelete;
    }

    public static function getId(): string
    {
        return 'delete';
    }

    public function processRequest(HttpRequest $request, bool $isSelectedAllRows, ?Filter $filter): ?Result
    {
        return null;
    }

    public function getControl(): ?array
    {
        if (!$this->canDelete)
        {
            return null;
        }

        return parent::getControl();
    }
}

var_dump((new DemoUnitRemoveAction(false))->getControl());

$control = (new DemoUnitRemoveAction(true))->getControl();

echo $control['TYPE'] . ' ' . $control['ID'] . ' ' . $control['TEXT'];
```

На сайте с русским языком код выведет:

```text
NULL
BUTTON grid_remove_button Удалить
```

## Смотрите также

- [Snippet::getRemoveButton](../../snippet/get-remove-button.md)
- [RemoveAction::getId](get-id.md)
- [Action::getControl](../action/get-control.md)
