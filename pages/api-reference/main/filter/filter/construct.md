---
title: Создать фильтр Filter::__construct
description: Конструктор Filter создает фильтр с идентификатором, основным провайдером данных и дополнительными провайдерами.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Filter::__construct` создает фильтр с идентификатором и провайдерами данных. Основной провайдер описывает поля и готовит условия. Дополнительные провайдеры добавляют свои поля, например пользовательские поля объекта.

Сигнатура метода в классе `Bitrix\Main\Filter\Filter`:

```php
function __construct($ID, DataProvider $entityDataProvider, ?array $extraDataProviders = null, ?array $params = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ID\* | `string` | Задает идентификатор фильтра. Совпадает с параметром `FILTER_ID` компонента `main.ui.filter` |
| entityDataProvider\* | `Bitrix\Main\Filter\DataProvider` | Задает основной провайдер данных |
| extraDataProviders | `array`, `null` | Задает массив дополнительных провайдеров [DataProvider](../data-provider/index.md). Конструктор пропускает элементы другого типа без ошибки. По умолчанию — `null` |
| params | `array`, `null` | Задает дополнительные параметры. Конструктор сохраняет массив в защищенное свойство `$params`, сам класс `Filter` его не читает. По умолчанию — `null`, конструктор заменяет его пустым массивом |

Тип `ID` в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Особенности

Конструктор не обращается к провайдерам. Фильтр запрашивает поля при первом вызове [getFields](get-fields.md) или методов, которые его вызывают.

## Примеры

**Пример.** Код создает фильтр с основным и дополнительным провайдером и выводит идентификаторы полей:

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
        ];
    }

    public function prepareFieldData($fieldID)
    {
        return null;
    }
}

final class DemoUnitExtraDataProvider extends DataProvider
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
            'UF_COLOR' => $this->createField('UF_COLOR', ['name' => 'Color', 'type' => 'string']),
        ];
    }

    public function prepareFieldData($fieldID)
    {
        return null;
    }
}

$settings = new Settings(['ID' => 'units_filter']);
$filter = new Filter(
    'units_filter',
    new DemoUnitDataProvider($settings),
    [new DemoUnitExtraDataProvider($settings)]
);

echo implode(', ', array_keys($filter->getFields()));
```

Код выведет `NAME, UF_COLOR`.

## Смотрите также

- [Filter::getFields](get-fields.md)
- [Filter::getEntityDataProvider](get-entity-data-provider.md)
