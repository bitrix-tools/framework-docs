---
title: Заменить действия кнопки Snippet::setButtonActions
description: Метод Snippet::setButtonActions заменяет ключ ONCHANGE в массиве кнопки и дополняет действия с подтверждением текстами окна по умолчанию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Snippet::setButtonActions` заменяет действия, которые кнопка выполняет при нажатии. Метод меняет переданный массив кнопки по ссылке — записывает в ключ `ONCHANGE` новые действия. Так готовой кнопке, например из [getRemoveButton](get-remove-button.md), задают свою функцию JavaScript.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet`:

```php
public function setButtonActions(array &$button, array $actions)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| button\* | `array` | Задает массив кнопки. Метод меняет его по ссылке |
| actions\* | `array` | Задает список действий. Каждое действие — массив с ключами `ACTION`, `DATA` и при необходимости `CONFIRM` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Если у действия с `CONFIRM`, равным `true`, ключ окна подтверждения пустой или не задан, метод подставляет текст по умолчанию на текущем языке. На русском `CONFIRM_MESSAGE` получает текст «Подтвердите действие для отмеченных элементов», `CONFIRM_APPLY_BUTTON` — «Подтвердить», `CONFIRM_CANCEL_BUTTON` — «Отменить».
- Для пустого массива `actions` метод записывает в `ONCHANGE` значение `null`, а не пустой массив.

## Примеры

**Пример.** Код заменяет действие кнопки удаления на вызов своей функции с подтверждением:

```php
<?php
use Bitrix\Main\Grid\Panel\Actions;
use Bitrix\Main\Grid\Panel\Snippet;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$snippet = new Snippet();
$button = $snippet->getRemoveButton();

$snippet->setButtonActions($button, [
    [
        'ACTION' => Actions::CALLBACK,
        'CONFIRM' => true,
        'DATA' => [
            ['JS' => 'BX.Demo.deleteSelected()'],
        ],
    ],
]);

var_export($button['ONCHANGE']);
```

На сайте с русским языком код выведет:

```text
array (
  0 => 
  array (
    'ACTION' => 'CALLBACK',
    'CONFIRM' => true,
    'DATA' => 
    array (
      0 => 
      array (
        'JS' => 'BX.Demo.deleteSelected()',
      ),
    ),
    'CONFIRM_MESSAGE' => 'Подтвердите действие для отмеченных элементов',
    'CONFIRM_APPLY_BUTTON' => 'Подтвердить',
    'CONFIRM_CANCEL_BUTTON' => 'Отменить',
  ),
)
```

## Смотрите также

- [Snippet::getRemoveButton](get-remove-button.md)
- [Snippet::getApplyButton](get-apply-button.md)
