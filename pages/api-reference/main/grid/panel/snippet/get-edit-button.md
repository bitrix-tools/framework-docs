---
title: Получить кнопку редактирования Snippet::getEditButton
description: Метод Snippet::getEditButton возвращает описание кнопки «Редактировать», которая переводит выбранные строки грида в режим редактирования.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Snippet::getEditButton` возвращает описание кнопки «Редактировать» для панели действий грида. Кнопка переводит выбранные строки в режим редактирования, скрывает остальные элементы панели и создает кнопки «Сохранить» и «Отменить».

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet`:

```php
public function getEditButton()
```

## Возвращаемое значение

Метод возвращает массив кнопки:

#|
|| Ключ | Описание ||
|| TYPE<br>`string` | Содержит тип элемента `BUTTON` ||
|| ID<br>`string` | Содержит идентификатор `grid_edit_button` ||
|| NAME<br>`string` | Содержит пустую строку ||
|| CLASS<br>`string` | Содержит CSS-классы `ui-btn-link ui-btn-icon-edit` ||
|| TEXT<br>`string` | Содержит текст кнопки на текущем языке, на русском — «Редактировать» ||
|| TITLE<br>`string` | Содержит всплывающую подсказку, на русском — «Редактировать отмеченные элементы» ||
|| ONCHANGE<br>`array` | Содержит три действия по нажатию:
- `CREATE` — создает на панели кнопки из [getSaveEditButton](get-save-edit-button.md) и [getCancelEditButton](get-cancel-edit-button.md),
- `CALLBACK` — вызывает `Grid.editSelected()`,
- `HIDE_ALL_EXPECT` — скрывает элементы панели, кроме `grid_save_button` и `grid_cancel_button` ||
|#

Метод запоминает массив в объекте `Snippet` и при повторном вызове возвращает тот же массив.

Подробнее о колонках, которые можно редактировать, — в разделе «Редактировать строки в таблице» статьи [Грид main.ui.grid](../../../../../ui/main-ui-grid.md#inline-edit).

## Примеры

**Пример.** Код выводит идентификатор и текст кнопки, ее действия и кнопки, которые она создает:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$button = (new Snippet())->getEditButton();

echo $button['ID'] . ' ' . $button['TEXT'] . "\n";
echo implode(', ', array_column($button['ONCHANGE'], 'ACTION')) . "\n";
echo implode(', ', array_column($button['ONCHANGE'][0]['DATA'], 'ID'));
```

На сайте с русским языком код выведет:

```text
grid_edit_button Редактировать
CREATE, CALLBACK, HIDE_ALL_EXPECT
grid_save_button, grid_cancel_button
```

## Смотрите также

- [Snippet::getEditAction](get-edit-action.md)
- [Snippet::getSaveEditButton](get-save-edit-button.md)
- [Snippet::getCancelEditButton](get-cancel-edit-button.md)
