---
title: Создать список действий Onchange::__construct
description: Конструктор Grid\Panel\Snippet\Onchange создает список действий элемента панели грида и дополняет действия с подтверждением текстами окна по умолчанию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Onchange::__construct` создает список действий для ключа `ONCHANGE` элемента панели. Действия с подтверждением конструктор дополняет текстами окна по умолчанию.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet\Onchange`:

```php
public function __construct($actions = array())
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| actions | `array` | Задает список действий. Каждое действие — массив с ключами `ACTION`, `DATA` и при необходимости `CONFIRM`. Ключи описаны на странице [Onchange](index.md). По умолчанию — пустой массив |

## Особенности

- Если у действия `CONFIRM` равен `true`, а ключ `CONFIRM_MESSAGE`, `CONFIRM_APPLY_BUTTON` или `CONFIRM_CANCEL_BUTTON` пустой или не задан, конструктор подставляет текст по умолчанию на текущем языке. На русском `CONFIRM_MESSAGE` получает текст «Подтвердите действие для отмеченных элементов», `CONFIRM_APPLY_BUTTON` — «Подтвердить», `CONFIRM_CANCEL_BUTTON` — «Отменить».
- Конструктор строго сравнивает `CONFIRM` с `true`. Для значений `'Y'` или `1` конструктор не подставляет тексты по умолчанию.
- Конструктор сохраняет ключи массива `actions`. Передавайте список с ключами-номерами от нуля, как его строит метод [addAction](add-action.md).
- Если `actions` пустой или не массив, конструктор не создает список. Тогда метод [toArray](to-array.md) возвращает `null`, пока код не добавит действие.

## Примеры

**Пример.** Код создает список из двух действий. Второе действие спрашивает подтверждение со своим текстом. Конструктор сам подставляет остальные тексты окна:

```php
<?php
use Bitrix\Main\Grid\Panel\Actions;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$onchange = new Onchange([
    [
        'ACTION' => Actions::SHOW_ALL,
        'DATA' => [],
    ],
    [
        'ACTION' => Actions::CALLBACK,
        'CONFIRM' => true,
        'CONFIRM_MESSAGE' => 'Archive selected units?',
        'DATA' => [
            ['JS' => 'BX.Demo.archiveSelected()'],
        ],
    ],
]);

$actions = $onchange->toArray();

echo $actions[1]['CONFIRM_MESSAGE'] . PHP_EOL;
echo $actions[1]['CONFIRM_APPLY_BUTTON'] . PHP_EOL;
echo $actions[1]['CONFIRM_CANCEL_BUTTON'];
```

На сайте с русским языком код выведет:

```text
Archive selected units?
Подтвердить
Отменить
```

## Смотрите также

- [Onchange::addAction](add-action.md)
- [Snippet::setButtonActions](../set-button-actions.md)
