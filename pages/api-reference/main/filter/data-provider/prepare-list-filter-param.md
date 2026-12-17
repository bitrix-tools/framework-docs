---
title: Подготовить условие поля DataProvider::prepareListFilterParam
description: Метод DataProvider::prepareListFilterParam получает массив фильтра по ссылке и меняет в нем условие одного поля. Фильтр вызывает его для каждого ключа в prepareListFilterParams.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DataProvider::prepareListFilterParam` меняет условие одного поля в массиве фильтра. В базовом классе метод ничего не делает.

Сигнатура метода в классе `Bitrix\Main\Filter\DataProvider`:

```php
public function prepareListFilterParam(array &$filter, $fieldID)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| filter\* | `array` | Массив фильтра для `getList`. Передается по ссылке: метод меняет его напрямую |
| fieldID\* | `string` | Идентификатор поля — текущий ключ массива фильтра |

## Возвращаемое значение

Метод ничего не возвращает. Результат работы — измененный массив `filter`.

## Особенности

Метод вызывается из [Filter::prepareListFilterParams](../filter/prepare-list-filter-params.md) для каждого ключа массива фильтра. Сам `prepareListFilterParams` вызывается из [getValue](../filter/get-value.md), после того как фильтр убрал поля, которые не описаны в фильтре, и до того, как применил [prepareFilterValue](prepare-filter-value.md).

Метод получает по ссылке весь массив, поэтому может менять не только условие своего поля. При этом вызывается он по одному ключу за раз, а `foreach` в `prepareListFilterParams` работает с исходным набором ключей.

Стандартный способ поменять обработку поля — заменить идентификатор на условие с оператором. Операторы разбирает класс `CSQLWhere`, поэтому ключ `%NAME` означает поиск по подстроке, а `>WEIGHT` — сравнение.

## Примеры

**Пример.** Провайдер заменяет точное совпадение по полю `NAME` на поиск по подстроке:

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
            'NAME' => $this->createField('NAME', ['name' => 'Name']),
        ];
    }

    public function prepareFieldData($fieldID)
    {
        return null;
    }

    public function prepareListFilterParam(array &$filter, $fieldID)
    {
        if ($fieldID === 'NAME' && isset($filter['NAME']))
        {
            $filter['%NAME'] = $filter['NAME'];
            unset($filter['NAME']);
        }
    }
}

$settings = new Settings(['ID' => 'demo_units_filter']);
$filter = new Filter($settings->getID(), new DemoUnitDataProvider($settings));

echo json_encode(
    $filter->getValue(['NAME' => 'kilo']),
    JSON_UNESCAPED_UNICODE
) . PHP_EOL;
```

Код выведет:

```text
{"%NAME":"kilo"}
```

## Смотрите также

- [DataProvider](index.md)
- [prepareFilterValue](prepare-filter-value.md)
- [Filter::prepareListFilterParams](../filter/prepare-list-filter-params.md)
- [Filter::getValue](../filter/get-value.md)
