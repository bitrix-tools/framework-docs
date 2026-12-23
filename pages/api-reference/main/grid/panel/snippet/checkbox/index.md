---
title: Grid\Panel\Snippet\Checkbox — флажок панели действий грида
description: Класс Bitrix\Main\Grid\Panel\Snippet\Checkbox собирает массив-описание флажка для панели групповых действий грида main.ui.grid из подписи, имени, значения и действий Onchange.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Panel\Snippet`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Checkbox` собирает описание флажка для панели групповых действий грида `main.ui.grid`. Флажок уточняет групповое действие, например добавляет к нему отправку уведомлений. Сеттеры задают подпись, имя, значение и действия флажка. Метод [toArray](to-array.md) возвращает массив для группы `ITEMS` параметра `ACTION_PANEL` компонента.

Действия флажка задает объект [Onchange](../onchange/index.md). Передайте его методом [setOnchange](set-onchange.md) до вызова `toArray`, даже если действий нет. Без этого вызова метод `toArray` завершится ошибкой.

Методы `set*` возвращают тот же объект, поэтому вызовы можно объединить в цепочку.

Класс [Snippet](../index.md) строит через `Checkbox` готовый флажок «Для всех». Метод [getForAllCheckbox](../get-for-all-checkbox.md) возвращает этот флажок. Для кнопки панели возьмите класс [Button](../button/index.md).

Подробнее о панели действий — в разделе «Добавить действия» статьи [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md#dobavit-dejstviya).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает флажок с типом `CHECKBOX` и случайным идентификатором | |
| [setValue](set-value.md) | Задает значение, которое отправляет отмеченный флажок | |
| [setId](set-id.md) | Задает идентификатор флажка | |
| [setName](set-name.md) | Задает имя флажка | |
| [setClass](set-class.md) | Задает CSS-класс флажка | |
| [setText](set-text.md) | Задает подпись флажка | |
| [setOnchange](set-onchange.md) | Задает действия, которые выполняет отмеченный флажок | |
| [toArray](to-array.md) | Возвращает массив-описание флажка для панели | |

В классе нет методов для подсказки и начального состояния флажка. Добавьте ключи `TITLE` и `CHECKED` в массив, который вернул [toArray](to-array.md#extra-keys).

## Примеры

**Пример.** Панель содержит флажок уведомления и кнопку, которая отправляет выбранные строки. Код добавляет к описанию флажка подсказку и начальное состояние:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet;
use Bitrix\Main\Grid\Panel\Snippet\Checkbox;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$notifyCheckbox =
    (new Checkbox())
        ->setId('demo_notify_checkbox')
        ->setName('demo_notify')
        ->setValue('Y')
        ->setText('Notify owner')
        ->setOnchange(new Onchange())
        ->toArray()
;
$notifyCheckbox['TITLE'] = 'Send a message to the unit owner';
$notifyCheckbox['CHECKED'] = true;

$actionPanel = [
    'GROUPS' => [
        [
            'ITEMS' => [
                $notifyCheckbox,
                (new Snippet())->getSendSelectedButton(),
            ],
        ],
    ],
];

foreach ($actionPanel['GROUPS'][0]['ITEMS'] as $item)
{
    echo $item['TYPE'] . ' ' . $item['ID'] . PHP_EOL;
}
```

Код выведет:

```text
CHECKBOX demo_notify_checkbox
BUTTON apply_button
```

Передайте `$actionPanel` в параметр `ACTION_PANEL` компонента `bitrix:main.ui.grid`. Когда пользователь нажмет кнопку, сервер получит значение отмеченного флажка в параметре POST `controls[demo_notify]`.

## Смотрите также

- [Grid\Panel\Snippet\Onchange](../onchange/index.md)
- [Grid\Panel\Snippet\Button](../button/index.md)
- [Snippet::getForAllCheckbox](../get-for-all-checkbox.md)
- [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md)
