---
title: Получить описание кнопки Button::toArray
description: Метод Grid\Panel\Snippet\Button::toArray возвращает массив-описание кнопки для группы ITEMS панели действий грида main.ui.grid.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Button::toArray` возвращает описание кнопки. Положите результат в группу `ITEMS` параметра `ACTION_PANEL` компонента `main.ui.grid`.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet\Button`:

```php
public function toArray()
```

## Возвращаемое значение

Метод возвращает массив кнопки:

#|
|| Ключ | Описание ||
|| TYPE<br>`string` | Содержит тип элемента `BUTTON` ||
|| ID<br>`string` | Содержит идентификатор из метода [setId](set-id.md). Если метод не вызывали — идентификатор, который задал [конструктор](construct.md) ||
|| NAME<br>`string` | Содержит имя из метода [setName](set-name.md) или пустую строку ||
|| CLASS<br>`string` | Содержит CSS-класс из метода [setClass](set-class.md) или пустую строку ||
|| TEXT<br>`string` | Содержит текст из метода [setText](set-text.md) или пустую строку ||
|| TITLE<br>`string` | Содержит подсказку из метода [setTitle](set-title.md) или пустую строку ||
|| ONCHANGE<br>`array`, `null` | Содержит список действий — результат метода [Onchange::toArray](../onchange/to-array.md). Если в объекте `Onchange` нет действий — `null` ||
|#

При каждом вызове метод строит массив из текущих значений.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Error` | Код не вызвал [setOnchange](set-onchange.md) до `toArray`. Метод вызывает `toArray` у свойства со значением `null`, и PHP выбрасывает ошибку `Call to a member function toArray() on null` |

## Примеры

**Пример.** Код собирает кнопку с одним действием и выводит ее описание:

```php
<?php
use Bitrix\Main\Grid\Panel\Actions;
use Bitrix\Main\Grid\Panel\Snippet\Button;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$onchange = new Onchange([
    [
        'ACTION' => Actions::CALLBACK,
        'DATA' => [
            ['JS' => 'BX.Demo.archiveSelected()'],
        ],
    ],
]);

$button =
    (new Button())
        ->setId('demo_archive_button')
        ->setClass('ui-btn-primary')
        ->setText('Archive')
        ->setOnchange($onchange)
;

var_export($button->toArray());
```

Код выведет:

```text
array (
  'TYPE' => 'BUTTON',
  'ID' => 'demo_archive_button',
  'NAME' => '',
  'CLASS' => 'ui-btn-primary',
  'TEXT' => 'Archive',
  'TITLE' => '',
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

- [Button::setOnchange](set-onchange.md)
- [Onchange::toArray](../onchange/to-array.md)
- [Snippet::setButtonActions](../set-button-actions.md)
