---
title: Получить поля для компонента Filter::getFieldArrays
description: Метод Filter::getFieldArrays возвращает поля фильтра массивами для параметра FILTER компонента main.ui.filter. Маска ограничивает набор полей.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Filter::getFieldArrays` возвращает поля фильтра массивами. Результат передают в параметр `FILTER` компонента `main.ui.filter`. Метод переводит каждое поле в массив через [Field::toArray](../field/to-array.md).

Сигнатура метода в классе `Bitrix\Main\Filter\Filter`:

```php
public function getFieldArrays(array $fieldMask = [])
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldMask | `array` | Задает идентификаторы полей, которые нужно вернуть. Метод сравнивает их с результатом [Field::getId](../field/get-id.md). По умолчанию — пустой массив, метод возвращает все поля |

## Возвращаемое значение

Метод возвращает список массивов полей в порядке [getFields](get-fields.md), а не в порядке маски. Массив поля содержит ключи:

- `id` и `name` — всегда,
- `type` — если тип поля задан,
- `default` со значением `true` — если фильтр показывает поле по умолчанию,
- `sectionId`, `icon`, `subtype`, `exclude` — если они заданы,
- ключи из данных поля, например `items` у списка.

## Особенности

Для поля с параметром `partial` метод дозагружает данные. Метод [Field::toArray](../field/to-array.md) вызывает метод `prepareFieldData` провайдера поля и добавляет ключи результата в массив.

## Примеры

**Пример.** Код получает массивы двух полей из трех. Поле `STATUS` получает варианты списка от провайдера:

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
            'NAME' => $this->createField('NAME', ['name' => 'Name', 'type' => 'string', 'default' => true]),
            'WEIGHT' => $this->createField('WEIGHT', ['name' => 'Weight', 'type' => 'number']),
            'STATUS' => $this->createField('STATUS', ['name' => 'Status', 'type' => 'list', 'partial' => true]),
        ];
    }

    public function prepareFieldData($fieldID)
    {
        if ($fieldID === 'STATUS')
        {
            return ['items' => ['active' => 'Active', 'archived' => 'Archived']];
        }

        return null;
    }
}

$settings = new Settings(['ID' => 'units_filter']);
$filter = new Filter('units_filter', new DemoUnitDataProvider($settings));

echo json_encode($filter->getFieldArrays(['STATUS', 'NAME']));
```

Код выведет `[{"id":"NAME","name":"Name","type":"string","default":true},{"id":"STATUS","name":"Status","type":"list","items":{"active":"Active","archived":"Archived"}}]`.

## Смотрите также

- [Filter::getFields](get-fields.md)
- [Filter::getID](get-id.md)
- [Options::getFilterLogic](../../ui/filter/options/get-filter-logic.md)
