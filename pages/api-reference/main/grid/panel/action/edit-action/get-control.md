---
title: Получить кнопку редактирования EditAction::getControl
description: Метод Grid\Panel\Action\EditAction::getControl возвращает описание стандартной кнопки «Редактировать» для панели грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EditAction::getControl` возвращает описание кнопки «Редактировать» для панели грида. Для этого метод вызывает [Snippet::getEditButton](../../snippet/get-edit-button.md) у нового объекта `Snippet`.

Кнопка переводит выбранные строки в режим редактирования и создает кнопки «Сохранить» и «Отменить».

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Action\EditAction`:

```php
public function getControl(): ?array
```

## Возвращаемое значение

Метод возвращает массив кнопки с идентификатором `grid_edit_button`. Ключи описаны на странице [Snippet::getEditButton](../../snippet/get-edit-button.md). Базовый метод не возвращает `null`.

## Особенности

- Наследник может переопределить метод, например чтобы изменить текст кнопки. Готовую кнопку можно взять из `parent::getControl` и заменить в ней нужные ключи.
- Чтобы скрыть кнопку, например от пользователя без права изменять записи, переопределите метод и верните `null`. Провайдер действий не добавляет элемент на панель.

## Примеры

**Пример.** Действие показывает кнопку только пользователю с правом изменять записи. Код создает действие для пользователя без права и с правом:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Grid\Panel\Action\EditAction;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitEditAction extends EditAction
{
    private bool $canEdit;

    public function __construct(bool $canEdit)
    {
        $this->canEdit = $canEdit;
    }

    public function processRequest(HttpRequest $request, bool $isSelectedAllRows, ?Filter $filter): ?Result
    {
        return null;
    }

    public function getControl(): ?array
    {
        if (!$this->canEdit)
        {
            return null;
        }

        return parent::getControl();
    }
}

var_dump((new DemoUnitEditAction(false))->getControl());

$control = (new DemoUnitEditAction(true))->getControl();

echo $control['TYPE'] . ' ' . $control['ID'] . ' ' . $control['TEXT'];
```

На сайте с русским языком код выведет:

```text
NULL
BUTTON grid_edit_button Редактировать
```

## Смотрите также

- [Snippet::getEditButton](../../snippet/get-edit-button.md)
- [Action::getControl](../action/get-control.md)
- [EditAction::getId](get-id.md)
