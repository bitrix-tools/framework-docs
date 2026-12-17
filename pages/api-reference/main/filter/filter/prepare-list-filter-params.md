---
title: Подготовить условия провайдером Filter::prepareListFilterParams
description: Метод Filter::prepareListFilterParams передает каждый ключ массива фильтра основному провайдеру, который меняет условие в массиве по ссылке.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Filter::prepareListFilterParams` передает условия фильтра основному провайдеру. Для каждого ключа массива метод вызывает `prepareListFilterParam($filter, $key)` провайдера. Провайдер меняет массив по ссылке, например заменяет ключ поля на ключ с оператором.

Сигнатура метода в классе `Bitrix\Main\Filter\Filter`:

```php
public function prepareListFilterParams(array &$filter)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| filter\* | `array` | Задает массив условий. Метод меняет переданный массив |

## Возвращаемое значение

Метод ничего не возвращает. Результат — измененный массив `filter`.

## Особенности

- Метод вызывает только основной провайдер. Дополнительные провайдеры условия не получают.
- Метод перебирает ключи исходного массива и не передает провайдеру ключи, которые тот добавил во время обхода.
- В базовом классе [DataProvider](../data-provider/index.md) метод [prepareListFilterParam](../data-provider/prepare-list-filter-param.md) ничего не меняет.

## Примеры

**Пример.** Провайдер превращает условие по названию в поиск подстроки `%NAME`:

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

    public function prepareListFilterParam(array &$filter, $fieldID)
    {
        if ($fieldID === 'NAME')
        {
            $filter['%NAME'] = $filter['NAME'];
            unset($filter['NAME']);
        }
    }
}

$settings = new Settings(['ID' => 'units_filter']);
$filter = new Filter('units_filter', new DemoUnitDataProvider($settings));

$listFilter = ['NAME' => 'kilo', 'WEIGHT' => 5];
$filter->prepareListFilterParams($listFilter);

echo json_encode($listFilter);
```

Код выведет `{"WEIGHT":5,"%NAME":"kilo"}`.

## Смотрите также

- [Filter::getValue](get-value.md)
- [Filter::getEntityDataProvider](get-entity-data-provider.md)
