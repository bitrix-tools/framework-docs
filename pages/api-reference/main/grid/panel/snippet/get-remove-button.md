---
title: Получить кнопку удаления Snippet::getRemoveButton
description: Метод Snippet::getRemoveButton возвращает описание кнопки «Удалить», которая после подтверждения удаляет выбранные строки грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Snippet::getRemoveButton` возвращает описание кнопки «Удалить» для панели действий грида. Кнопка показывает окно подтверждения и вызывает `Grid.removeSelected()`.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet`:

```php
public function getRemoveButton()
```

## Возвращаемое значение

Метод возвращает массив кнопки:

#|
|| Ключ | Описание ||
|| TYPE<br>`string` | Содержит тип элемента `BUTTON` ||
|| ID<br>`string` | Содержит идентификатор `grid_remove_button` ||
|| NAME<br>`string` | Содержит пустую строку ||
|| CLASS<br>`string` | Содержит CSS-классы `ui-btn-link ui-btn-icon-cancel` ||
|| TEXT<br>`string` | Содержит текст кнопки на текущем языке, на русском — «Удалить» ||
|| TITLE<br>`string` | Содержит всплывающую подсказку, на русском — «Удалить отмеченные элементы» ||
|| ONCHANGE<br>`array` | Содержит одно действие `CALLBACK` с ключами:
- `CONFIRM` — `true`, окно подтверждения перед вызовом,
- `CONFIRM_MESSAGE` — текст окна, на русском — «Подтвердите действие для отмеченных элементов»,
- `CONFIRM_APPLY_BUTTON` — текст кнопки подтверждения, на русском — «Удалить»,
- `CONFIRM_CANCEL_BUTTON` — текст кнопки отмены, на русском — «Отменить»,
- `DATA` — вызов `Grid.removeSelected()` ||
|#

Метод запоминает массив в объекте `Snippet` и при повторном вызове возвращает тот же массив.

Чтобы кнопка вызывала свою функцию JavaScript, замените ее действия методом [setButtonActions](set-button-actions.md). Подробнее о том, как обработать запрос удаления на сервере, — в разделе «Обработать действия на сервере» статьи [Грид main.ui.grid](../../../../../ui/main-ui-grid.md#server-actions).

## Примеры

**Пример.** Код выводит идентификатор кнопки и действие по нажатию:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$button = (new Snippet())->getRemoveButton();

echo $button['ID'] . "\n";
var_export($button['ONCHANGE'][0]);
```

На сайте с русским языком код выведет:

```text
grid_remove_button
array (
  'ACTION' => 'CALLBACK',
  'CONFIRM' => true,
  'CONFIRM_APPLY_BUTTON' => 'Удалить',
  'DATA' => 
  array (
    0 => 
    array (
      'JS' => 'Grid.removeSelected()',
    ),
  ),
  'CONFIRM_MESSAGE' => 'Подтвердите действие для отмеченных элементов',
  'CONFIRM_CANCEL_BUTTON' => 'Отменить',
)
```

## Смотрите также

- [Snippet::getRemoveAction](get-remove-action.md)
- [Snippet::setButtonActions](set-button-actions.md)
- [Snippet::getForAllCheckbox](get-for-all-checkbox.md)
