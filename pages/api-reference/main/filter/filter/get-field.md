---
title: Получить поле по идентификатору Filter::getField
description: Метод Filter::getField возвращает поле фильтра по ключу в массиве полей или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Filter::getField` возвращает поле фильтра по идентификатору. Метод берет массив полей из [getFields](get-fields.md) и ищет поле по ключу.

Сигнатура метода в классе `Bitrix\Main\Filter\Filter`:

```php
public function getField($fieldID)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldID\* | `string` | Задает идентификатор поля — ключ в массиве, который вернул метод `prepareFields` провайдера |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект [Field](../field/index.md). Если поля с таким ключом нет, метод возвращает `null`.

## Примеры

**Пример.** Код получает поле `WEIGHT` и проверяет поле, которого нет:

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

$settings = new Settings(['ID' => 'units_filter']);
$filter = new Filter('units_filter', new DemoUnitDataProvider($settings));

$field = $filter->getField('WEIGHT');

echo $field->getName() . ' ' . $field->getType() . ' ';
var_dump($filter->getField('COLOR'));
```

Код выведет `Weight number NULL`.

## Смотрите также

- [Filter::getFields](get-fields.md)
