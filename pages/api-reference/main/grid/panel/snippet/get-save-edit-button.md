---
title: Получить кнопку сохранения Snippet::getSaveEditButton
description: Метод Snippet::getSaveEditButton возвращает описание кнопки «Сохранить», которая сохраняет строки грида в режиме редактирования.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Snippet::getSaveEditButton` возвращает описание кнопки «Сохранить» для режима редактирования строк грида. Кнопка из [getEditButton](get-edit-button.md) сама создает эту кнопку на панели, поэтому метод редко вызывают отдельно.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet`:

```php
public function getSaveEditButton()
```

## Возвращаемое значение

Метод возвращает массив кнопки:

#|
|| Ключ | Описание ||
|| TYPE<br>`string` | Содержит тип элемента `BUTTON` ||
|| ID<br>`string` | Содержит идентификатор `grid_save_button` ||
|| NAME<br>`string` | Содержит пустую строку ||
|| CLASS<br>`string` | Содержит CSS-класс `ui-btn-success` ||
|| TEXT<br>`string` | Содержит текст кнопки на текущем языке, на русском — «Сохранить» ||
|| TITLE<br>`string` | Содержит пустую строку ||
|| ONCHANGE<br>`array` | Содержит три действия по нажатию:
- `SHOW_ALL` — показывает скрытые элементы панели,
- `CALLBACK` — вызывает `Grid.editSelectedSave()`,
- `REMOVE` — убирает с панели кнопки `grid_save_button` и `grid_cancel_button` ||
|#

Метод запоминает массив в объекте `Snippet` и при повторном вызове возвращает тот же массив.

## Примеры

**Пример.** Код выводит описание кнопки:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$button = (new Snippet())->getSaveEditButton();

echo $button['ID'] . ' ' . $button['TEXT'] . "\n";
var_export($button['ONCHANGE']);
```

На сайте с русским языком код выведет:

```text
grid_save_button Сохранить
array (
  0 => 
  array (
    'ACTION' => 'SHOW_ALL',
    'DATA' => 
    array (
    ),
  ),
  1 => 
  array (
    'ACTION' => 'CALLBACK',
    'DATA' => 
    array (
      0 => 
      array (
        'JS' => 'Grid.editSelectedSave()',
      ),
    ),
  ),
  2 => 
  array (
    'ACTION' => 'REMOVE',
    'DATA' => 
    array (
      0 => 
      array (
        'ID' => 'grid_save_button',
      ),
      1 => 
      array (
        'ID' => 'grid_cancel_button',
      ),
    ),
  ),
)
```

## Смотрите также

- [Snippet::getCancelEditButton](get-cancel-edit-button.md)
- [Snippet::getEditButton](get-edit-button.md)
