---
title: HTML поля DataProvider::prepareFieldHtml
description: Метод DataProvider::prepareFieldHtml возвращает HTML, который добавляется к данным частичного поля. Базовый класс возвращает пустую строку, поэтому наследник переопределяет метод, только если полю нужна подсказка.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DataProvider::prepareFieldHtml` возвращает HTML поля, который попадает в массив поля. В базовом классе метод возвращает пустую строку.

Сигнатура метода в классе `Bitrix\Main\Filter\DataProvider`:

```php
public function prepareFieldHtml(Field $field)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| field\* | [Field](../field/index.md) | Объект поля, для которого собирают HTML |

## Возвращаемое значение

Метод возвращает строку с HTML. Пустая строка означает, что HTML нет и ключ `html` в массив поля не попадает.

## Особенности

Метод вызывается из [Field::prepareHtml](../field/prepare-html.md), когда класс собирает данные частичного поля. Цепочка вызовов: [Field::toArray](../field/to-array.md) вызывает [Field::assemble](../field/assemble.md), а `assemble` вызывает `prepareHtml`.

HTML добавляется только в двух случаях: поле создано с параметром `'partial' => true` и метод [prepareFieldData](prepare-field-data.md) вернул массив.

Готовую строку [Field::assemble](../field/assemble.md) записывает в ключ `html` массива данных поля.

## Примеры

**Пример.** Наследник возвращает подсказку для поля `WEIGHT`:

```php
<?php
use Bitrix\Main\Filter\DataProvider;
use Bitrix\Main\Filter\Field;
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
            'WEIGHT' => $this->createField('WEIGHT', [
                'name' => 'Weight',
                'partial' => true,
            ]),
        ];
    }

    public function prepareFieldData($fieldID)
    {
        return ['items' => ['1' => 'kilogram']];
    }

    public function prepareFieldHtml(Field $field)
    {
        return $field->getId() === 'WEIGHT'
            ? '<span class="hint">Weight in kilograms</span>'
            : '';
    }
}

$settings = new Settings(['ID' => 'demo_units_filter']);
$filter = new Filter($settings->getID(), new DemoUnitDataProvider($settings));

echo json_encode($filter->getFieldArrays(), JSON_UNESCAPED_UNICODE) . PHP_EOL;
```

Код выведет:

```text
[{"id":"WEIGHT","name":"Weight","items":{"1":"kilogram"},"html":"<span class=\"hint\">Weight in kilograms<\/span>"}]
```

## Смотрите также

- [DataProvider](index.md)
- [prepareFieldData](prepare-field-data.md)
- [Filter::getFieldArrays](../filter/get-field-arrays.md)
