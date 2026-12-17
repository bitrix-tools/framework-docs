---
title: Дополнительные данные поля DataProvider::prepareFieldData
description: Абстрактный метод DataProvider::prepareFieldData возвращает данные частичного поля, например варианты списка, или null. Его вызывает класс Field, когда собирает массив поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DataProvider::prepareFieldData` возвращает дополнительные данные одного поля. В базовом классе метод объявлен абстрактным.

Сигнатура метода в классе `Bitrix\Main\Filter\DataProvider`:

```php
abstract public function prepareFieldData($fieldID);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldID\* | `string` | Идентификатор поля — ключ массива из [prepareFields](prepare-fields.md) |

## Возвращаемое значение

Метод возвращает массив или `null`, если дополнительных данных у поля нет. Ключи массива становятся ключами массива поля в [Field::toArray](../field/to-array.md): например, `items` для вариантов списка или `params` для параметров интерфейса.

## Особенности

Метод вызывается только для поля, созданного с параметром `'partial' => true`. Цепочка вызовов: [Filter::getFieldArrays](../filter/get-field-arrays.md) вызывает [Field::toArray](../field/to-array.md), тот вызывает [Field::assemble](../field/assemble.md), а `assemble` вызывает `Field::prepareData`. `prepareData` передает провайдеру идентификатор поля.

Метод не вызывается, если массив поля запросили с параметром `lightweight`: в этом случае [Field::toArray](../field/to-array.md) возвращает результат до сборки данных.

Если метод вернул массив, [Field::assemble](../field/assemble.md) дополнительно вызывает [prepareFieldHtml](prepare-field-html.md) и добавляет ключ `html`, когда тот вернул непустую строку.

## Примеры

**Пример.** Поле `WEIGHT` объявлено частичным. Метод возвращает варианты списка, и они попадают в массив поля:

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
            'WEIGHT' => $this->createField('WEIGHT', [
                'name' => 'Weight',
                'type' => 'list',
                'partial' => true,
            ]),
        ];
    }

    public function prepareFieldData($fieldID)
    {
        if ($fieldID === 'WEIGHT')
        {
            return ['items' => ['1' => 'kilogram', '1000' => 'ton']];
        }

        return null;
    }
}

$settings = new Settings(['ID' => 'demo_units_filter']);
$filter = new Filter($settings->getID(), new DemoUnitDataProvider($settings));

echo json_encode($filter->getFieldArrays(), JSON_UNESCAPED_UNICODE) . PHP_EOL;
```

Код выведет:

```text
[{"id":"WEIGHT","name":"Weight","type":"list","items":{"1":"kilogram","1000":"ton"}}]
```

## Смотрите также

- [DataProvider](index.md)
- [prepareFields](prepare-fields.md)
- [prepareFieldHtml](prepare-field-html.md)
- [Filter::getFieldArrays](../filter/get-field-arrays.md)
