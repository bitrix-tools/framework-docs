---
title: Подготовить список с несколькими значениями Field::multiSelect
description: Метод Field::multiSelect возвращает готовое описание списка с выбором нескольких вариантов для фильтра main.ui.filter.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::multiSelect` возвращает описание списка, в котором пользователь выбирает несколько вариантов. Компонент `main.ui.filter` вызывает метод для полей с типом `list` и параметром `multiple`.

Сигнатура метода в классе `Bitrix\Main\UI\Filter\Field`:

```php
public static function multiSelect($name, $items, $defaultValues = array(), $label = "", $placeholder = "")
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает код поля. По этому коду фильтр возвращает значение |
| items\* | `array` | Задает варианты списка. Каждый вариант — массив с ключами `NAME` и `VALUE` |
| defaultValues | `array` | Задает выбранные варианты — список массивов с ключами `NAME` и `VALUE`. По умолчанию — пустой массив. Тогда ни один вариант не выбран |
| label | `string` | Задает подпись поля в интерфейсе. По умолчанию — пустая строка |
| placeholder | `string` | Задает подсказку в пустом поле. Компонент показывает ее, только если не включен параметр `ENABLE_LABEL`. По умолчанию — пустая строка |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает массив с описанием поля.

| Ключ | Тип | Описание |
| --- | --- | --- |
| `ID` | `string` | Идентификатор вида `field_<код поля>` |
| `TYPE` | `string` | Всегда `MULTI_SELECT` |
| `NAME` | `string` | Код поля из параметра `name` |
| `VALUE` | `array` | Выбранные варианты из параметра `defaultValues` |
| `PLACEHOLDER` | `string` | Подсказка из параметра `placeholder` |
| `LABEL` | `string` | Подпись из параметра `label` |
| `ITEMS` | `array` | Варианты из параметра `items` |
| `PARAMS` | `array` | Массив `['isMulti' => true]` |

## Особенности

- В параметре `defaultValues` передавайте варианты целиком, а не их значения. Метод не ищет вариант по значению.
- Метод не выбирает первый вариант, если `defaultValues` пустой. Этим он отличается от метода [select](select.md).

## Примеры

**Пример.** Код готовит список статусов. По значениям `new` и `done` он отбирает варианты, которые выбраны сразу:

```php
<?php
use Bitrix\Main\UI\Filter\Field;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$items = [
    ['NAME' => 'Новый', 'VALUE' => 'new'],
    ['NAME' => 'В работе', 'VALUE' => 'progress'],
    ['NAME' => 'Выполнен', 'VALUE' => 'done'],
];

$selected = array_values(array_filter(
    $items,
    static fn(array $item): bool => in_array($item['VALUE'], ['new', 'done'], true)
));

$field = Field::multiSelect('STATUS', $items, $selected, 'Статус');

echo json_encode($field['VALUE'], JSON_UNESCAPED_UNICODE) . PHP_EOL;
echo json_encode($field['PARAMS']);
```

Код выведет:

```text
[{"NAME":"Новый","VALUE":"new"},{"NAME":"Выполнен","VALUE":"done"}]
{"isMulti":true}
```

## Смотрите также

- [Field::select](select.md)
- [Options::getFilter](../options/get-filter.md)
