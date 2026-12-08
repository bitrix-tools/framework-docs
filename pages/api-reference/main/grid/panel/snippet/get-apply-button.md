---
title: Получить кнопку «Применить» с действиями Snippet::getApplyButton
description: Метод Snippet::getApplyButton возвращает описание кнопки «Применить» с действиями из переданного массива.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Snippet::getApplyButton` возвращает описание кнопки «Применить» с действиями из ключа `ONCHANGE` массива `params`. Кнопку используют, когда действие по нажатию задает код страницы.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet`:

```php
public function getApplyButton(array $params)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

#|
|| Параметр | Тип | Описание ||
|| params\* | `array` | Задает параметры кнопки. Метод читает один ключ:
- `ONCHANGE` — массив действий по нажатию в том же формате, что ключ `ONCHANGE` других кнопок.

Если ключа нет или он не массив, кнопка получает пустой массив действий ||
|#

## Возвращаемое значение

Метод возвращает массив кнопки:

#|
|| Ключ | Описание ||
|| TYPE<br>`string` | Содержит тип элемента `BUTTON` ||
|| ID<br>`string` | Содержит идентификатор `apply_button` ||
|| CLASS<br>`string` | Содержит CSS-класс `ui-btn-primary` ||
|| TEXT<br>`string` | Содержит текст кнопки на текущем языке, на русском — «Применить» ||
|| ONCHANGE<br>`array` | Содержит действия из `params['ONCHANGE']` без изменений ||
|#

В массиве нет ключей `NAME` и `TITLE`. Метод строит массив при каждом вызове и не запоминает его.

## Особенности

Метод не дополняет действия с `CONFIRM` текстами окна подтверждения, как это делает [setButtonActions](set-button-actions.md). Кнопка [getSendSelectedButton](get-send-selected-button.md) получает тот же идентификатор `apply_button`, поэтому не размещайте обе кнопки на одной панели.

## Примеры

**Пример.** Код создает кнопку, которая вызывает функцию JavaScript страницы:

```php
<?php
use Bitrix\Main\Grid\Panel\Actions;
use Bitrix\Main\Grid\Panel\Snippet;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$button = (new Snippet())->getApplyButton([
    'ONCHANGE' => [
        [
            'ACTION' => Actions::CALLBACK,
            'DATA' => [
                ['JS' => 'BX.Demo.archiveSelected()'],
            ],
        ],
    ],
]);

var_export($button);
```

На сайте с русским языком код выведет:

```text
array (
  'TYPE' => 'BUTTON',
  'ID' => 'apply_button',
  'CLASS' => 'ui-btn-primary',
  'TEXT' => 'Применить',
  'ONCHANGE' => 
  array (
    0 => 
    array (
      'ACTION' => 'CALLBACK',
      'DATA' => 
      array (
        0 => 
        array (
          'JS' => 'BX.Demo.archiveSelected()',
        ),
      ),
    ),
  ),
)
```

## Смотрите также

- [Snippet::getSendSelectedButton](get-send-selected-button.md)
- [Snippet::setButtonActions](set-button-actions.md)
