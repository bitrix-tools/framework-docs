---
title: Подготовить значения фильтра DataProvider::prepareFilterValue
description: Метод DataProvider::prepareFilterValue получает массив значений фильтра и возвращает подготовленный массив для getList. Базовый класс возвращает массив без изменений.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DataProvider::prepareFilterValue` готовит весь массив значений фильтра к выборке. В базовом классе метод возвращает аргумент без изменений.

Сигнатура метода в классе `Bitrix\Main\Filter\DataProvider`:

```php
public function prepareFilterValue(array $rawFilterValue): array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| rawFilterValue\* | `array` | Значения фильтра после удаления служебных полей и подготовки условий |

## Возвращаемое значение

Метод возвращает массив значений для `getList`. Базовый класс возвращает тот же массив, который получил.

## Особенности

Метод вызывается из `Filter::prepareFilterValue`, а тот — из [Filter::getValue](../filter/get-value.md). Порядок в `getValue` такой:

1. убрать поля, которых нет среди полей фильтра,
2. вызвать [prepareListFilterParam](prepare-list-filter-param.md) для каждого ключа,
3. вызвать `prepareFilterValue`,
4. убрать служебные поля и постфиксы `main.ui.filter`.

В отличие от `prepareListFilterParam`, метод получает массив по значению и передает результат дальше. Если вернуть новый массив, он заменит подготовленный.

`Filter::prepareFilterValue` обходит основной провайдер и все дополнительные провайдеры по очереди: результат предыдущего провайдера становится аргументом следующего.

## Примеры

**Пример.** Провайдер превращает выбранный вариант списка в диапазон:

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
            'WEIGHT' => $this->createField('WEIGHT', ['name' => 'Weight']),
        ];
    }

    public function prepareFieldData($fieldID)
    {
        return null;
    }

    public function prepareFilterValue(array $rawFilterValue): array
    {
        if (($rawFilterValue['WEIGHT'] ?? '') === 'heavy')
        {
            unset($rawFilterValue['WEIGHT']);
            $rawFilterValue['>=WEIGHT'] = 1000;
        }

        return $rawFilterValue;
    }
}

$settings = new Settings(['ID' => 'demo_units_filter']);
$filter = new Filter($settings->getID(), new DemoUnitDataProvider($settings));

echo json_encode(
    $filter->getValue(['WEIGHT' => 'heavy']),
    JSON_UNESCAPED_UNICODE
) . PHP_EOL;
```

Код выведет:

```text
{">=WEIGHT":1000}
```

## Смотрите также

- [DataProvider](index.md)
- [prepareListFilterParam](prepare-list-filter-param.md)
- [Filter::getValue](../filter/get-value.md)
