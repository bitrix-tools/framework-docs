---
title: Grid\Panel\Snippet\Button — кнопка панели действий грида
description: Класс Bitrix\Main\Grid\Panel\Snippet\Button собирает массив-описание кнопки для панели групповых действий грида main.ui.grid из текста, CSS-класса и действий Onchange.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Panel\Snippet`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Button` собирает описание кнопки для панели групповых действий грида `main.ui.grid`. Сеттеры задают текст, подсказку, CSS-класс и действия кнопки. Метод [toArray](to-array.md) возвращает массив для группы `ITEMS` параметра `ACTION_PANEL` компонента.

Действия кнопки задает объект [Onchange](../onchange/index.md). Передайте его методом [setOnchange](set-onchange.md) до вызова `toArray`. Без этого вызова метод `toArray` завершится ошибкой.

Методы `set*` возвращают тот же объект, поэтому вызовы можно объединить в цепочку.

Класс [Snippet](../index.md) строит через `Button` готовые кнопки «Редактировать», «Сохранить», «Отменить», «Удалить» и кнопку из метода [getSendSelectedButton](../get-send-selected-button.md). Для стандартного действия возьмите готовую кнопку `Snippet`. Свою кнопку соберите через класс `Button`. Массив кнопки можно описать и без класса — ключи перечислены на странице [toArray](to-array.md).

Подробнее о панели действий — в разделе «Добавить действия» статьи [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md#dobavit-dejstviya).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает кнопку с типом `BUTTON` и случайным идентификатором | |
| [setTitle](set-title.md) | Задает всплывающую подсказку кнопки | |
| [setId](set-id.md) | Задает идентификатор кнопки | |
| [setName](set-name.md) | Задает имя кнопки | |
| [setClass](set-class.md) | Задает CSS-класс кнопки | |
| [setText](set-text.md) | Задает текст кнопки | |
| [setOnchange](set-onchange.md) | Задает действия, которые кнопка выполняет при нажатии | |
| [toArray](to-array.md) | Возвращает массив-описание кнопки для панели | |

## Примеры

**Пример.** Кнопка спрашивает подтверждение и вызывает функцию JavaScript. Код собирает такую кнопку и кладет ее в панель действий:

```php
<?php
use Bitrix\Main\Grid\Panel\Actions;
use Bitrix\Main\Grid\Panel\Snippet\Button;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$onchange = new Onchange();
$onchange->addAction([
    'ACTION' => Actions::CALLBACK,
    'CONFIRM' => true,
    'DATA' => [
        ['JS' => 'BX.Demo.archiveSelected()'],
    ],
]);

$archiveButton =
    (new Button())
        ->setId('demo_archive_button')
        ->setClass('ui-btn-primary')
        ->setText('Archive')
        ->setTitle('Archive selected units')
        ->setOnchange($onchange)
        ->toArray()
;

$actionPanel = [
    'GROUPS' => [
        [
            'ITEMS' => [
                $archiveButton,
            ],
        ],
    ],
];

echo $archiveButton['TYPE'] . ' ' . $archiveButton['ID'] . PHP_EOL;
echo $archiveButton['ONCHANGE'][0]['CONFIRM_APPLY_BUTTON'];
```

На сайте с русским языком код выведет:

```text
BUTTON demo_archive_button
Подтвердить
```

Передайте `$actionPanel` в параметр `ACTION_PANEL` компонента `bitrix:main.ui.grid`.

## Смотрите также

- [Grid\Panel\Snippet\Onchange](../onchange/index.md)
- [Grid\Panel\Snippet](../index.md)
- [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md)
