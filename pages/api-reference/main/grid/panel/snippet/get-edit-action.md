---
title: Получить пункт редактирования для списка Snippet::getEditAction
description: Метод Snippet::getEditAction возвращает пункт «Редактировать» для выпадающего списка действий на панели грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Snippet::getEditAction` возвращает пункт «Редактировать» для выпадающего списка действий на панели грида. Пункт выполняет те же действия, что кнопка [getEditButton](get-edit-button.md). Пункт передают в массив `ITEMS` элемента панели типа `DROPDOWN`.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet`:

```php
public function getEditAction()
```

## Возвращаемое значение

Метод возвращает массив пункта:

#|
|| Ключ | Описание ||
|| NAME<br>`string` | Содержит название пункта на текущем языке, на русском — «Редактировать» ||
|| VALUE<br>`string` | Содержит значение пункта `edit` ||
|| ONCHANGE<br>`array` | Содержит три действия при выборе пункта:
- `CREATE` — создает на панели кнопки из [getSaveEditButton](get-save-edit-button.md) и [getCancelEditButton](get-cancel-edit-button.md),
- `CALLBACK` — вызывает `Grid.editSelected()`,
- `HIDE_ALL_EXPECT` — скрывает элементы панели, кроме `grid_save_button` и `grid_cancel_button` ||
|#

Метод строит массив при каждом вызове и не запоминает его.

## Примеры

**Пример.** Код собирает выпадающий список с пунктами «Редактировать» и «Удалить» и выводит значения пунктов:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet;
use Bitrix\Main\Grid\Panel\Types;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$snippet = new Snippet();

$dropdown = [
    'TYPE' => Types::DROPDOWN,
    'ID' => 'demo_actions',
    'NAME' => 'demo_actions',
    'ITEMS' => [
        $snippet->getEditAction(),
        $snippet->getRemoveAction(),
    ],
];

foreach ($dropdown['ITEMS'] as $item)
{
    echo $item['VALUE'] . ' ' . $item['NAME'] . "\n";
}
```

На сайте с русским языком код выведет:

```text
edit Редактировать
remove Удалить
```

## Смотрите также

- [Snippet::getEditButton](get-edit-button.md)
- [Snippet::getRemoveAction](get-remove-action.md)
