---
title: Добавить действие Onchange::addAction
description: Метод Grid\Panel\Snippet\Onchange::addAction добавляет действие в конец списка ONCHANGE элемента панели грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Onchange::addAction` добавляет действие в конец списка. Как и [конструктор](construct.md), метод дополняет действие с подтверждением текстами окна по умолчанию.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet\Onchange`:

```php
public function addAction($action = array())
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| action | `array` | Задает действие — массив с ключами `ACTION`, `DATA` и при необходимости `CONFIRM`. Ключи описаны на странице [Onchange](index.md). По умолчанию — пустой массив |

## Возвращаемое значение

Метод ничего не возвращает. Вызовы нельзя объединить в цепочку.

## Особенности

- Если `CONFIRM` равен `true`, а ключ `CONFIRM_MESSAGE`, `CONFIRM_APPLY_BUTTON` или `CONFIRM_CANCEL_BUTTON` пустой или не задан, метод подставляет текст по умолчанию на текущем языке. Метод строго сравнивает `CONFIRM` с `true`.
- Метод не проверяет действие. Без аргумента метод добавляет в список пустой массив.

## Примеры

**Пример.** Код собирает действия кнопки, как у кнопки «Сохранить» в режиме редактирования. Действия показывают все элементы панели, вызывают метод грида и убирают кнопки режима редактирования:

```php
<?php
use Bitrix\Main\Grid\Panel\Actions;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$onchange = new Onchange();
$onchange->addAction([
    'ACTION' => Actions::SHOW_ALL,
    'DATA' => [],
]);
$onchange->addAction([
    'ACTION' => Actions::CALLBACK,
    'DATA' => [
        ['JS' => 'Grid.editSelectedSave()'],
    ],
]);
$onchange->addAction([
    'ACTION' => Actions::REMOVE,
    'DATA' => [
        ['ID' => 'grid_save_button'],
        ['ID' => 'grid_cancel_button'],
    ],
]);

foreach ($onchange->toArray() as $action)
{
    echo $action['ACTION'] . PHP_EOL;
}
```

Код выведет:

```text
SHOW_ALL
CALLBACK
REMOVE
```

## Смотрите также

- [Onchange::__construct](construct.md)
- [Onchange::toArray](to-array.md)
- [Snippet::getSaveEditButton](../get-save-edit-button.md)
