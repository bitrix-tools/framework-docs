---
title: Получить кнопку отмены редактирования Snippet::getCancelEditButton
description: Метод Snippet::getCancelEditButton возвращает описание кнопки «Отменить», которая выключает режим редактирования строк грида без сохранения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Snippet::getCancelEditButton` возвращает описание кнопки «Отменить» для режима редактирования строк грида. Кнопка из [getEditButton](get-edit-button.md) сама создает эту кнопку на панели, поэтому метод редко вызывают отдельно.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet`:

```php
public function getCancelEditButton()
```

## Возвращаемое значение

Метод возвращает массив кнопки:

#|
|| Ключ | Описание ||
|| TYPE<br>`string` | Содержит тип элемента `BUTTON` ||
|| ID<br>`string` | Содержит идентификатор `grid_cancel_button` ||
|| NAME<br>`string` | Содержит пустую строку ||
|| CLASS<br>`string` | Содержит CSS-класс `ui-btn-danger` ||
|| TEXT<br>`string` | Содержит текст кнопки на текущем языке, на русском — «Отменить» ||
|| TITLE<br>`string` | Содержит пустую строку ||
|| ONCHANGE<br>`array` | Содержит три действия по нажатию:
- `SHOW_ALL` — показывает все элементы панели,
- `CALLBACK` — вызывает `Grid.editSelectedCancel()`,
- `REMOVE` — убирает с панели кнопки `grid_save_button` и `grid_cancel_button` ||
|#

Метод запоминает массив в объекте `Snippet` и при повторном вызове возвращает тот же массив.

## Примеры

**Пример.** Код выводит идентификатор, текст и действия кнопки:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$button = (new Snippet())->getCancelEditButton();

echo $button['ID'] . ' ' . $button['TEXT'] . "\n";
echo implode(', ', array_column($button['ONCHANGE'], 'ACTION')) . "\n";
echo $button['ONCHANGE'][1]['DATA'][0]['JS'];
```

На сайте с русским языком код выведет:

```text
grid_cancel_button Отменить
SHOW_ALL, CALLBACK, REMOVE
Grid.editSelectedCancel()
```

## Смотрите также

- [Snippet::getSaveEditButton](get-save-edit-button.md)
- [Snippet::getEditButton](get-edit-button.md)
