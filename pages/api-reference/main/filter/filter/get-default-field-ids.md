---
title: Получить поля по умолчанию Filter::getDefaultFieldIDs
description: Метод Filter::getDefaultFieldIDs возвращает идентификаторы полей, которые провайдер отметил параметром default.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Filter::getDefaultFieldIDs` возвращает идентификаторы полей, которые фильтр показывает по умолчанию. Провайдер отмечает такое поле параметром `default` со значением `true` при создании поля.

Сигнатура метода в классе `Bitrix\Main\Filter\Filter`:

```php
public function getDefaultFieldIDs()
```

## Возвращаемое значение

Метод возвращает массив идентификаторов — ключей из массива [getFields](get-fields.md), у полей которых метод `isDefault` возвращает `true`. Если таких полей нет, метод возвращает пустой массив.

## Примеры

**Пример.** Код выводит поля по умолчанию:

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
            'NAME' => $this->createField('NAME', ['name' => 'Name', 'default' => true]),
            'WEIGHT' => $this->createField('WEIGHT', ['name' => 'Weight', 'type' => 'number']),
            'STATUS' => $this->createField('STATUS', ['name' => 'Status', 'default' => true]),
        ];
    }

    public function prepareFieldData($fieldID)
    {
        return null;
    }
}

$settings = new Settings(['ID' => 'units_filter']);
$filter = new Filter('units_filter', new DemoUnitDataProvider($settings));

echo implode(', ', $filter->getDefaultFieldIDs());
```

Код выведет `NAME, STATUS`.

## Смотрите также

- [Filter::getFields](get-fields.md)
- [Filter::getFieldArrays](get-field-arrays.md)
