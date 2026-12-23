---
title: Подготовить числовое поле Field::number
description: Метод Field::number возвращает готовое описание числового поля для фильтра main.ui.filter. Пользователь задает точное значение, диапазон, условие «больше» или «меньше».
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::number` возвращает описание числового поля. Пользователь выбирает способ сравнения — точное значение, диапазон, «больше чем» или «меньше чем» — и вводит числа. Компонент `main.ui.filter` вызывает метод для полей с типом `number`.

Сигнатура метода в классе `Bitrix\Main\UI\Filter\Field`:

```php
public static function number(
    $name,
    $type = NumberType::SINGLE,
    $values = [],
    $label = "",
    $placeholder = "",
    $exclude = [],
    $include = [],
    $messages = []
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает код поля. По этому коду фильтр возвращает значение |
| type | `string` | Задает выбранный подтип — константу `NumberType`. По умолчанию — `NumberType::SINGLE` |
| values | `array` | Задает начальные числа в ключах `_from` и `_to`. По умолчанию — пустой массив. Тогда метод записывает в оба ключа пустые строки |
| label | `string` | Задает подпись поля в интерфейсе. По умолчанию — пустая строка |
| placeholder | `string` | Задает подсказку. Метод записывает ее в описание, но компонент `main.ui.filter` не показывает подсказку в числовом поле. По умолчанию — пустая строка |
| exclude | `array` | Задает подтипы `NumberType`, которые нужно убрать из выбора. По умолчанию — пустой массив |
| include | `array` | Задает дополнительные подтипы `AdditionalNumberType`. По умолчанию — пустой массив |
| messages | `array` | Задает свои названия подтипов. Ключ — код текста, например `MAIN_UI_FILTER__NUMBER_SINGLE`. По умолчанию — пустой массив |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

### Подтипы {#subtypes}

Классы `NumberType` и `AdditionalNumberType` находятся в пространстве имен `Bitrix\Main\UI\Filter`.

| Константа | Значение | Название в интерфейсе | Код текста для `messages` |
| --- | --- | --- | --- |
| `NumberType::SINGLE` | `exact` | Точно | `MAIN_UI_FILTER__NUMBER_SINGLE` |
| `NumberType::RANGE` | `range` | Диапазон | `MAIN_UI_FILTER__NUMBER_RANGE` |
| `NumberType::MORE` | `more` | Больше чем | `MAIN_UI_FILTER__NUMBER_MORE` |
| `NumberType::LESS` | `less` | Меньше чем | `MAIN_UI_FILTER__NUMBER_LESS` |
| `AdditionalNumberType::BEFORE_N` | `before_n` | Предыдущие N | `MAIN_UI_FILTER__NUMBER_BEFORE_N` |

В таблице — названия из русской локализации.

## Возвращаемое значение

Метод возвращает массив с описанием поля.

| Ключ | Тип | Описание |
| --- | --- | --- |
| `ID` | `string` | Идентификатор вида `field_<код поля>` |
| `TYPE` | `string` | Всегда `NUMBER` |
| `NAME` | `string` | Код поля из параметра `name` |
| `SUB_TYPE` | `array` | Выбранный подтип с ключами `NAME` и `VALUE` |
| `SUB_TYPES` | `array` | Список доступных подтипов с ключами `NAME` и `VALUE` |
| `VALUES` | `array` | Начальные числа из параметра `values` |
| `LABEL` | `string` | Подпись из параметра `label` |
| `PLACEHOLDER` | `string` | Подсказка из параметра `placeholder` |
| `SELECT_PARAMS` | `array` | Массив `['isMulti' => false]` |

## Особенности

- Подтип из параметра `type` должен остаться в списке. Если убрать его через `exclude` или передать неизвестное значение, метод вызывает предупреждение PHP и записывает в `SUB_TYPE` значение `null`. Если исключаете `NumberType::SINGLE`, передайте в `type` другой подтип.
- Компонент всегда вызывает метод с подтипом `NumberType::SINGLE`. Поэтому не указывайте `NumberType::SINGLE` в ключе `exclude` поля в параметре `FILTER`.
- Дополнительный подтип не может быть выбранным сразу. Метод ищет значение параметра `type` только среди констант `NumberType`.
- Метод [Options::getFilterLogic](../options/get-filter-logic.md) не строит условие для подтипа `before_n`. Прочитайте число из ключа `<код поля>_to` результата [Options::getFilter](../options/get-filter.md) и постройте условие в своем коде.
- Метод не дополняет массив `values`. Если передаете значения, задавайте оба ключа — `_from` и `_to`.

## Примеры

**Пример.** Код готовит поле «Вес» с диапазоном от `1` до `5`. Он убирает подтип «Точно» и меняет название подтипа «Больше чем»:

```php
<?php
use Bitrix\Main\UI\Filter\Field;
use Bitrix\Main\UI\Filter\NumberType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = Field::number(
    'WEIGHT',
    NumberType::RANGE,
    ['_from' => '1', '_to' => '5'],
    'Вес',
    '',
    [NumberType::SINGLE],
    [],
    ['MAIN_UI_FILTER__NUMBER_MORE' => 'Тяжелее чем']
);

echo $field['SUB_TYPE']['VALUE'] . PHP_EOL;
echo json_encode($field['VALUES']) . PHP_EOL;

foreach ($field['SUB_TYPES'] as $subtype)
{
    echo $subtype['VALUE'] . ': ' . $subtype['NAME'] . PHP_EOL;
}
```

Для русского языка код выведет:

```text
range
{"_from":"1","_to":"5"}
range: Диапазон
more: Тяжелее чем
less: Меньше чем
```

## Смотрите также

- [Field::date](date.md)
- [Options::fetchNumberFieldValue](../options/fetch-number-field-value.md)
