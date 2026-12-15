---
title: Получить значения для выборки Filter::getValue
description: Метод Filter::getValue берет значения фильтра main.ui.filter, убирает служебные и чужие ключи, передает условия провайдерам и возвращает массив для getList.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Filter::getValue` возвращает значения фильтра, подготовленные для `getList`. Метод работает с переданным массивом или с текущими значениями фильтра пользователя.

Сигнатура метода в классе `Bitrix\Main\Filter\Filter`:

```php
public function getValue(?array $rawValue = null): array
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| rawValue | `array`, `null` | Задает значения фильтра в формате `main.ui.filter`. По умолчанию — `null`, метод берет текущие значения пользователя |

## Возвращаемое значение

Метод возвращает массив условий для `getList`. Если значений нет, метод возвращает пустой массив.

## Особенности

Метод готовит значения по шагам:

1. Берет значения. Если `rawValue` не передан, создает объект [UI\Filter\Options](../../ui/filter/options/index.md) и объединяет оператором `+` результаты [getFilter](../../ui/filter/options/get-filter.md) и [getFilterLogic](../../ui/filter/options/get-filter-logic.md). В `getFilterLogic` метод передает поля из [getFieldArrays](get-field-arrays.md). Для `Options` берет идентификатор из настроек основного провайдера — `getSettings()->getID()`, а не из [getID](get-id.md).
2. Убирает ключи, которые не относятся к полям фильтра. Оставляет служебные ключи `FILTER_ID`, `FILTER_APPLIED`, `PRESET_ID`, `FIND` и идентификаторы полей. Идентификатор поля может стоять с оператором в начале, например `>WEIGHT`, или с суффиксом `main.ui.filter`, например `WEIGHT_from`.
3. Вызывает [prepareListFilterParams](prepare-list-filter-params.md), чтобы основной провайдер подготовил условия.
4. Передает массив в `prepareFilterValue` основного провайдера, затем дополнительных.
5. Убирает служебные ключи и ключи с суффиксами `_datesel`, `_month`, `_quarter`, `_year`, `_days`, `_numsel`, `_from`, `_to`, `_isEmpty`, `_hasAnyValue`, `_label`.

Метод убирает строку поиска `FIND`. Если она нужна, получите ее методом [Options::getSearchString](../../ui/filter/options/get-search-string.md).

## Примеры

**Пример.** Код передает значения фильтра с числовым диапазоном, строкой поиска и чужим ключом `COLOR`. Дополнительный провайдер переводит статус в верхний регистр:

```php
<?php
use Bitrix\Main\Filter\DataProvider;
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Filter\Settings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitDataProvider extends DataProvider
{
    public function __construct(private Settings $settings)
    {
    }

    public function getSettings()
    {
        return $this->settings;
    }

    public function prepareFields()
    {
        return [
            'NAME' => $this->createField('NAME', ['name' => 'Name', 'type' => 'string']),
            'WEIGHT' => $this->createField('WEIGHT', ['name' => 'Weight', 'type' => 'number']),
        ];
    }

    public function prepareFieldData($fieldID)
    {
        return null;
    }
}

final class DemoStatusDataProvider extends DataProvider
{
    public function __construct(private Settings $settings)
    {
    }

    public function getSettings()
    {
        return $this->settings;
    }

    public function prepareFields()
    {
        return [
            'STATUS' => $this->createField('STATUS', ['name' => 'Status', 'type' => 'list']),
        ];
    }

    public function prepareFieldData($fieldID)
    {
        return null;
    }

    public function prepareFilterValue(array $rawFilterValue): array
    {
        if (isset($rawFilterValue['STATUS']))
        {
            $rawFilterValue['STATUS'] = strtoupper($rawFilterValue['STATUS']);
        }

        return $rawFilterValue;
    }
}

$settings = new Settings(['ID' => 'units_filter']);
$filter = new Filter(
    'units_filter',
    new DemoUnitDataProvider($settings),
    [new DemoStatusDataProvider($settings)]
);

$value = $filter->getValue([
    'FILTER_ID' => 'units_filter',
    'FILTER_APPLIED' => true,
    'PRESET_ID' => 'tmp_filter',
    'FIND' => 'kilo',
    'NAME' => 'Kilogram',
    'WEIGHT_numsel' => 'more',
    'WEIGHT_from' => '10',
    'WEIGHT_to' => '',
    '>WEIGHT' => '10',
    'STATUS' => 'active',
    'COLOR' => 'red',
]);

echo json_encode($value);
```

Код выведет `{"NAME":"Kilogram",">WEIGHT":"10","STATUS":"ACTIVE"}`.

## Смотрите также

- [Filter::prepareListFilterParams](prepare-list-filter-params.md)
- [Options::getFilter](../../ui/filter/options/get-filter.md)
- [Options::getFilterLogic](../../ui/filter/options/get-filter-logic.md)
