---
title: Собрать поля фильтра DataProvider::prepareFields
description: Абстрактный метод DataProvider::prepareFields возвращает массив полей фильтра с идентификаторами в ключах. Фильтр вызывает его из getFields и добавляет поля дополнительных провайдеров.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DataProvider::prepareFields` возвращает список полей фильтра. В базовом классе метод объявлен абстрактным.

Сигнатура метода в классе `Bitrix\Main\Filter\DataProvider`:

```php
abstract public function prepareFields();
```

## Возвращаемое значение

Метод возвращает массив объектов [Field](../field/index.md) с идентификаторами полей в ключах:

```php
[
    'NAME' => Field,
    'WEIGHT' => Field,
]
```

## Особенности

Поля собирает метод [Filter::getFields](../filter/get-fields.md). Результат он кеширует в защищенном свойстве `fields` и пересобирает только у нового объекта фильтра. Поля дополнительных провайдеров фильтр добавляет оператором `+=`, поэтому поле с уже занятым идентификатором не заменяется.

Поле создают защищенным методом `createField($fieldID, $params)`. Ключи массива `$params` становятся свойствами объекта [Field](../field/index.md):

| Ключ | Что задает |
| --- | --- |
| `name` | Название поля для интерфейса. Если ключа нет, базовый класс подставляет идентификатор |
| `type` | Тип поля: `string`, `number`, `list`, `date`, `custom` и другие |
| `default` | Признак поля, которое фильтр показывает по умолчанию |
| `partial` | Признак частичного поля. Для такого поля фильтр вызывает [prepareFieldData](prepare-field-data.md) |
| `data` | Произвольные данные поля |
| `subtype` | Подтип поля |
| `exclude` | Значения, которые исключаются из поля |

## Примеры

**Пример.** Провайдер возвращает два поля: строковое и числовое. Числовое поле помечено как показываемое по умолчанию:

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
            'WEIGHT' => $this->createField('WEIGHT', [
                'name' => 'Weight',
                'type' => 'number',
                'default' => true,
            ]),
        ];
    }

    public function prepareFieldData($fieldID)
    {
        return null;
    }
}

$settings = new Settings(['ID' => 'demo_units_filter']);
$provider = new DemoUnitDataProvider($settings);

echo implode(', ', array_keys($provider->prepareFields())) . PHP_EOL;

$filter = new Filter($settings->getID(), $provider);
echo implode(', ', $filter->getDefaultFieldIDs()) . PHP_EOL;
```

Код выведет:

```text
NAME, WEIGHT
WEIGHT
```

## Смотрите также

- [DataProvider](index.md)
- [prepareFieldData](prepare-field-data.md)
- [Filter::getFields](../filter/get-fields.md)
- [Filter::getDefaultFieldIDs](../filter/get-default-field-ids.md)
