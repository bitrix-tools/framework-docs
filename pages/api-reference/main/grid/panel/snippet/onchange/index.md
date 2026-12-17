---
title: Grid\Panel\Snippet\Onchange — действия элемента панели грида
description: Класс Bitrix\Main\Grid\Panel\Snippet\Onchange собирает список действий для ключа ONCHANGE элемента панели групповых действий грида и дополняет подтверждения текстами по умолчанию.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Panel\Snippet`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Onchange` собирает массив для ключа `ONCHANGE` элемента панели групповых действий грида `main.ui.grid`. Панель выполняет эти действия, когда пользователь использует элемент, например нажимает кнопку.

Каждое действие — массив с ключами:

- `ACTION` — код действия, константа класса `Bitrix\Main\Grid\Panel\Actions`, например `Actions::CALLBACK`,
- `DATA` — данные действия, например `[['JS' => 'Grid.removeSelected()']]` для `CALLBACK`,
- `CONFIRM` — `true`, если перед действием панель спрашивает подтверждение,
- `CONFIRM_MESSAGE`, `CONFIRM_APPLY_BUTTON`, `CONFIRM_CANCEL_BUTTON` — текст окна подтверждения и подписи его кнопок.

Если `CONFIRM` равен `true`, а текст окна или подпись кнопки пустые или не заданы, класс подставляет текст по умолчанию на текущем языке. Класс не проверяет остальные ключи и передает их как есть.

Массив `ONCHANGE` можно описать и без класса. Класс нужен, если действие с подтверждением должно получить стандартные тексты окна. Класс [Snippet](../index.md) тоже строит `ONCHANGE` через `Onchange` — для большинства готовых кнопок и в методе [setButtonActions](../set-button-actions.md).

Подробнее о панели действий — в разделе «Добавить действия» статьи [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md#dobavit-dejstviya).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает список из переданных действий | |
| [addAction](add-action.md) | Добавляет действие в конец списка | |
| [toArray](to-array.md) | Возвращает список действий для ключа `ONCHANGE` | |

## Примеры

**Пример.** Код собирает кнопку панели, которая спрашивает подтверждение и вызывает функцию JavaScript:

```php
<?php
use Bitrix\Main\Grid\Panel\Actions;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;
use Bitrix\Main\Grid\Panel\Types;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$onchange = new Onchange();
$onchange->addAction([
    'ACTION' => Actions::CALLBACK,
    'CONFIRM' => true,
    'DATA' => [
        ['JS' => 'BX.Demo.archiveSelected()'],
    ],
]);

$button = [
    'TYPE' => Types::BUTTON,
    'ID' => 'demo_archive_button',
    'TEXT' => 'Archive',
    'ONCHANGE' => $onchange->toArray(),
];

echo $button['ONCHANGE'][0]['DATA'][0]['JS'] . PHP_EOL;
echo $button['ONCHANGE'][0]['CONFIRM_APPLY_BUTTON'];
```

На сайте с русским языком код выведет:

```text
BX.Demo.archiveSelected()
Подтвердить
```

Передайте `$button` в группу `ITEMS` параметра `ACTION_PANEL` компонента `bitrix:main.ui.grid`.

## Смотрите также

- [Grid\Panel\Snippet](../index.md)
- [Snippet::setButtonActions](../set-button-actions.md)
- [Grid\Panel\Action\Action](../../action/action/index.md)
- [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md)
