---
title: Получить описание флажка Checkbox::toArray
description: Метод Grid\Panel\Snippet\Checkbox::toArray возвращает массив-описание флажка для группы ITEMS панели действий грида main.ui.grid.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Checkbox::toArray` возвращает описание флажка. Положите результат в группу `ITEMS` параметра `ACTION_PANEL` компонента `main.ui.grid`.

Сигнатура метода в классе `Bitrix\Main\Grid\Panel\Snippet\Checkbox`:

```php
public function toArray()
```

## Возвращаемое значение

Метод возвращает массив флажка:

#|
|| Ключ | Описание ||
|| TYPE<br>`string` | Содержит тип элемента `CHECKBOX` ||
|| ID<br>`string` | Содержит идентификатор из метода [setId](set-id.md). Если метод не вызывали — идентификатор, который задал [конструктор](construct.md) ||
|| NAME<br>`string` | Содержит имя из метода [setName](set-name.md) или пустую строку ||
|| CLASS<br>`string` | Содержит CSS-класс из метода [setClass](set-class.md) или пустую строку ||
|| LABEL<br>`string` | Содержит подпись из метода [setText](set-text.md) или пустую строку ||
|| VALUE<br>`string` | Содержит значение из метода [setValue](set-value.md) или пустую строку ||
|| ONCHANGE<br>`array`, `null` | Содержит список действий — результат метода [Onchange::toArray](../onchange/to-array.md). Если в объекте `Onchange` нет действий — `null` ||
|#

При каждом вызове метод строит массив из текущих значений.

## Подсказка и начальное состояние {#extra-keys}

Шаблон компонента `main.ui.grid` читает у флажка еще три ключа, которых нет в результате метода:

- `TITLE` — всплывающая подсказка,
- `CHECKED` — `true`, если флажок отмечен при выводе панели,
- `DISABLED` — `true`, если нужно вывести контейнер флажка с CSS-классом `main-grid-disable`.

Добавьте ключи `TITLE` и `CHECKED` в массив после вызова `toArray`, как в примере. Если подсказка не нужна, запишите в `TITLE` пустую строку. Для неотмеченного флажка запишите в `CHECKED` значение `false`. Ключ `DISABLED` необязательный.

Без ключей `TITLE` и `CHECKED` шаблон выводит флажок без подсказки и отметки, но PHP выдает предупреждения `Undefined array key`. Предупреждений нет только у флажка «Для всех» из метода [getForAllCheckbox](../get-for-all-checkbox.md).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Error` | Код не вызвал [setOnchange](set-onchange.md) до `toArray`. Метод вызывает `toArray` у свойства со значением `null`, и PHP выбрасывает ошибку `Call to a member function toArray() on null` |

## Примеры

**Пример.** Код собирает флажок без действий, добавляет подсказку и начальное состояние и выводит описание:

```php
<?php
use Bitrix\Main\Grid\Panel\Snippet\Checkbox;
use Bitrix\Main\Grid\Panel\Snippet\Onchange;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$checkbox =
    (new Checkbox())
        ->setId('demo_notify_checkbox')
        ->setName('demo_notify')
        ->setValue('Y')
        ->setText('Notify owner')
        ->setOnchange(new Onchange())
;

$item = $checkbox->toArray();
$item['TITLE'] = '';
$item['CHECKED'] = false;

var_export($item);
```

Код выведет:

```text
array (
  'TYPE' => 'CHECKBOX',
  'ID' => 'demo_notify_checkbox',
  'NAME' => 'demo_notify',
  'CLASS' => '',
  'LABEL' => 'Notify owner',
  'VALUE' => 'Y',
  'ONCHANGE' => NULL,
  'TITLE' => '',
  'CHECKED' => false,
)
```

## Смотрите также

- [Checkbox::setOnchange](set-onchange.md)
- [Onchange::toArray](../onchange/to-array.md)
- [Snippet::getForAllCheckbox](../get-for-all-checkbox.md)
