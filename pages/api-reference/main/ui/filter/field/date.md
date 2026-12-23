---
title: Подготовить поле даты Field::date
description: Метод Field::date возвращает готовое описание поля даты для фильтра main.ui.filter. Пользователь выбирает готовый период, точную дату или диапазон.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::date` возвращает описание поля даты. Пользователь выбирает готовый период, например «Текущий месяц», точную дату или диапазон. Компонент `main.ui.filter` вызывает метод для полей с типом `date`.

Сигнатура метода в классе `Bitrix\Main\UI\Filter\Field`:

```php
public static function date(
    $name,
    $type = DateType::NONE,
    $values = [],
    $label = "",
    $placeholder = "",
    $enableTime = false,
    $exclude = [],
    $include = [],
    $allowYearsSwithcer = false,
    $messages = []
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает код поля. По этому коду фильтр возвращает значение |
| type | `string` | Задает выбранный подтип — константу `DateType`. По умолчанию — `DateType::NONE` |
| values | `array` | Задает начальные значения. Ключи описаны в разделе [Начальные значения](#values). По умолчанию — пустой массив. Тогда метод записывает во все ключи пустые строки |
| label | `string` | Задает подпись поля в интерфейсе. По умолчанию — пустая строка |
| placeholder | `string` | Задает подсказку в полях ввода даты и числа дней. По умолчанию — пустая строка |
| enableTime | `bool` | Задает, выбирает ли пользователь время вместе с датой. Если параметр не логического типа, метод заменяет его на `false`. По умолчанию — `false` |
| exclude | `array` | Задает подтипы `DateType`, которые нужно убрать из выбора. По умолчанию — пустой массив |
| include | `array` | Задает дополнительные подтипы `AdditionalDateType`. По умолчанию — пустой массив |
| allowYearsSwithcer | `bool` | Задает, нужен ли список с вариантами «Учитывать год» и «Не учитывать год». Если параметр равен `true`, метод добавляет список в ключ `YEARS_SWITCHER`. По умолчанию — `false` |
| messages | `array` | Задает свои названия подтипов, месяцев и кварталов. Ключ — код текста, например `MAIN_UI_FILTER_FIELD_SUBTYPE_NONE`. По умолчанию — пустой массив |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

### Подтипы {#subtypes}

Значение каждой константы совпадает с ее именем. Например, `DateType::RANGE` равна строке `RANGE`. Код текста для параметра `messages` состоит из `MAIN_UI_FILTER_FIELD_SUBTYPE_` и значения константы. В таблицах — названия из русской локализации.

Класс `Bitrix\Main\UI\Filter\DateType` объявляет основные подтипы. Метод добавляет в поле все, кроме исключенных.

| Константа `DateType` | Название в интерфейсе |
| --- | --- |
| `NONE` | Любая дата |
| `YESTERDAY` | Вчера |
| `CURRENT_DAY` | Сегодня |
| `TOMORROW` | Завтра |
| `CURRENT_WEEK` | Текущая неделя |
| `CURRENT_MONTH` | Текущий месяц |
| `CURRENT_QUARTER` | Текущий квартал |
| `LAST_7_DAYS` | Последние 7 дней |
| `LAST_30_DAYS` | Последние 30 дней |
| `LAST_60_DAYS` | Последние 60 дней |
| `LAST_90_DAYS` | Последние 90 дней |
| `PREV_DAYS` | Последние N дней |
| `NEXT_DAYS` | Следующие N дней |
| `MONTH` | Месяц |
| `QUARTER` | Квартал |
| `YEAR` | Год |
| `EXACT` | Точная дата |
| `LAST_WEEK` | Прошлая неделя |
| `LAST_MONTH` | Прошлый месяц |
| `RANGE` | Диапазон |
| `NEXT_WEEK` | Следующая неделя |
| `NEXT_MONTH` | Следующий месяц |

Класс `Bitrix\Main\UI\Filter\AdditionalDateType` объявляет дополнительные подтипы. Метод добавляет в поле только подтипы из параметра `include`.

| Константа `AdditionalDateType` | Название в интерфейсе |
| --- | --- |
| `CUSTOM_DATE` | Произвольная дата |
| `PREV_DAY` | Предыдущий N день |
| `NEXT_DAY` | Следующий N день |
| `MORE_THAN_DAYS_AGO` | Более N дней назад |
| `AFTER_DAYS` | Через N дней |

### Начальные значения {#values}

| Ключ | Описание |
| --- | --- |
| `_from`, `_to` | Начало и конец диапазона. Для точной даты компонент берет `_from` |
| `_days` | Число дней для подтипов с N |
| `_month` | Номер месяца строкой, например `'3'` |
| `_quarter` | Номер квартала строкой |
| `_year` | Год строкой |
| `_allow_year` | `'1'` — учитывать год, `'0'` — не учитывать |

Метод не дополняет массив `values`. Если передаете значения, задавайте все ключи.

## Возвращаемое значение

Метод возвращает массив с описанием поля.

| Ключ | Тип | Описание |
| --- | --- | --- |
| `ID` | `string` | Идентификатор вида `field_<код поля>` |
| `TYPE` | `string` | Всегда `DATE` |
| `NAME` | `string` | Код поля из параметра `name` |
| `SUB_TYPE` | `array` | Выбранный подтип с ключами `NAME` и `VALUE`. Если подтипа из параметра `type` нет среди основных подтипов поля — пустой массив |
| `SUB_TYPES` | `array` | Список доступных подтипов с ключами `NAME` и `VALUE`. У подтипа `CUSTOM_DATE` есть и ключ `DECL` — описание поля из метода [customDate](custom-date.md) |
| `MONTH`, `QUARTER`, `YEAR` | `array` | Текущий месяц, квартал и год с ключами `NAME` и `VALUE` |
| `MONTHS`, `QUARTERS` | `array` | Списки всех месяцев и кварталов |
| `YEARS` | `array` | Список лет по убыванию — от текущего года плюс 5 до текущего года минус 20 |
| `VALUES` | `array` | Начальные значения из параметра `values` |
| `PLACEHOLDER` | `string` | Подсказка из параметра `placeholder` |
| `LABEL` | `string` | Подпись из параметра `label` |
| `ENABLE_TIME` | `bool` | Выбирает ли пользователь время |
| `SELECT_PARAMS` | `array` | Массив `['isMulti' => false]` |
| `YEARS_SWITCHER` | `array` или `null` | Описание списка из метода [select](select.md) с кодом `<код поля>_allow_year`. Если параметр `allowYearsSwithcer` равен `false` — `null` |

## Особенности

- Метод определяет текущие месяц, квартал и год по дате сервера. Не кешируйте описание надолго.
- Подтипы `AdditionalDateType`, в том числе `CUSTOM_DATE`, передавайте в параметре `include`. Дополнительный подтип не может быть выбранным сразу.
- Для подтипа `CUSTOM_DATE` метод [Options::getFilter](../options/get-filter.md) возвращает списки в ключах с постфиксами `_days`, `_month` и `_year`. У отдельного типа `custom_date` постфиксы другие — `_days`, `_months` и `_years`. Ключа `<код поля>_datesel` в результате нет. Метод [Options::getFilterLogic](../options/get-filter-logic.md) не строит условие для этого подтипа, поэтому постройте его в своем коде. Как подготовить значения — на странице [Field::customDate](custom-date.md).
- Подтип `MORE_THAN_DAYS_AGO` отбирает один день, а не все более ранние даты. Например, для `3` это день, который был четыре дня назад. Чтобы отобрать все более ранние даты, постройте условие в своем коде.
- Вариант «Не учитывать год» не меняет границы периода. Метод `getFilter` возвращает выбор пользователя в ключе `<код поля>_allow_year`, а границы `_from` и `_to` по-прежнему содержат год. Постройте условие без года в своем коде.
- Параметр `messages` меняет название подтипа `CUSTOM_DATE`, но не меняет тексты внутри этого подтипа и в списке `YEARS_SWITCHER`.

## Примеры

**Пример.** Код готовит поле «Дата создания» с выбранным текущим месяцем. Он оставляет три основных подтипа, добавляет подтип «Предыдущий N день» и меняет название подтипа «Любая дата»:

```php
<?php
use Bitrix\Main\UI\Filter\AdditionalDateType;
use Bitrix\Main\UI\Filter\DateType;
use Bitrix\Main\UI\Filter\Field;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$allowed = [DateType::NONE, DateType::CURRENT_MONTH, DateType::RANGE];

$field = Field::date(
    'CREATED',
    DateType::CURRENT_MONTH,
    [],
    'Дата создания',
    '',
    true,
    array_diff(DateType::getList(), $allowed),
    [AdditionalDateType::PREV_DAY],
    false,
    ['MAIN_UI_FILTER_FIELD_SUBTYPE_NONE' => 'За все время']
);

echo $field['SUB_TYPE']['VALUE'] . PHP_EOL;
var_dump($field['ENABLE_TIME']);

foreach ($field['SUB_TYPES'] as $subtype)
{
    echo $subtype['VALUE'] . ': ' . $subtype['NAME'] . PHP_EOL;
}
```

Для русского языка код выведет:

```text
CURRENT_MONTH
bool(true)
NONE: За все время
CURRENT_MONTH: Текущий месяц
RANGE: Диапазон
PREV_DAY: Предыдущий N день
```

## Смотрите также

- [Field::customDate](custom-date.md)
- [Options::calcDates](../options/calc-dates.md)
- [Options::fetchDateFieldValue](../options/fetch-date-field-value.md)
