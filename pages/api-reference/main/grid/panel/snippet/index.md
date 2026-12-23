---
title: Grid\Panel\Snippet — готовые элементы панели действий грида
description: Класс Bitrix\Main\Grid\Panel\Snippet возвращает массивы-описания стандартных кнопок, пунктов списка и флажка для панели групповых действий грида main.ui.grid.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Panel`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Snippet` возвращает готовые описания элементов для панели групповых действий грида `main.ui.grid`. Каждый элемент уже содержит обработчик нажатия — вызов метода JavaScript-объекта грида, например `Grid.removeSelected()`.

Методы `get*Button` и `getForAllCheckbox` возвращают элементы для группы `ITEMS` параметра `ACTION_PANEL` компонента. Методы `getEditAction` и `getRemoveAction` возвращают пункты для `ITEMS` элемента `DROPDOWN`.

Класс подходит для стандартных действий — редактировать, удалить, применить, выбрать все записи. Для своего действия опишите массив элемента сами или замените обработчик готовой кнопки методом [setButtonActions](set-button-actions.md).

Класс берет тексты кнопок из языкового файла модуля `main` на текущем языке. Методы `getEditButton`, `getSaveEditButton`, `getCancelEditButton`, `getRemoveButton` и `getForAllCheckbox` запоминают массив в объекте `Snippet`, и повторный вызов у того же объекта возвращает тот же массив.

Подробнее о панели действий — в разделе «Добавить стандартные кнопки панели» статьи [Грид main.ui.grid](../../../../../ui/main-ui-grid.md#panel-snippet).

**Пример.** Код собирает панель с кнопками «Редактировать» и «Удалить» и флажком «Для всех» и выводит тип и идентификатор каждого элемента:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$snippet = new Snippet();

$actionPanel = [
    'GROUPS' => [
        [
            'ITEMS' => [
                $snippet->getEditButton(),
                $snippet->getRemoveButton(),
                $snippet->getForAllCheckbox(),
            ],
        ],
    ],
];

foreach ($actionPanel['GROUPS'][0]['ITEMS'] as $item)
{
    echo $item['TYPE'] . ' ' . $item['ID'] . "\n";
}
```

Код выведет:

```text
BUTTON grid_edit_button
BUTTON grid_remove_button
CHECKBOX actallrows_
```

Передайте `$actionPanel` в параметр `ACTION_PANEL` компонента `bitrix:main.ui.grid`.

## Методы класса

### Кнопки панели

| Метод | Описание | С версии |
| --- | --- | --- |
| [getEditButton](get-edit-button.md) | Возвращает кнопку «Редактировать», которая включает редактирование выбранных строк | |
| [getSaveEditButton](get-save-edit-button.md) | Возвращает кнопку «Сохранить» для режима редактирования | |
| [getCancelEditButton](get-cancel-edit-button.md) | Возвращает кнопку «Отменить» для режима редактирования | |
| [getRemoveButton](get-remove-button.md) | Возвращает кнопку «Удалить» с подтверждением | |
| [getApplyButton](get-apply-button.md) | Возвращает кнопку «Применить» с переданными действиями | |
| [getSendSelectedButton](get-send-selected-button.md) | Возвращает кнопку «Применить», которая отправляет выбранные строки на сервер | |
| [getForAllCheckbox](get-for-all-checkbox.md) | Возвращает флажок «Для всех» | |

### Пункты выпадающего списка

| Метод | Описание | С версии |
| --- | --- | --- |
| [getEditAction](get-edit-action.md) | Возвращает пункт «Редактировать» для выпадающего списка действий | |
| [getRemoveAction](get-remove-action.md) | Возвращает пункт «Удалить» для выпадающего списка действий | |

### Настройка элементов

| Метод | Описание | С версии |
| --- | --- | --- |
| [setButtonActions](set-button-actions.md) | Заменяет действия, которые кнопка выполняет при нажатии | |

## Смотрите также

- [Grid\Panel\Snippet\Checkbox](checkbox/index.md)
- [Grid\Panel\Action\Action](../action/action/index.md)
- [Grid\Options](../../options/index.md)
- [Грид main.ui.grid](../../../../../ui/main-ui-grid.md)
