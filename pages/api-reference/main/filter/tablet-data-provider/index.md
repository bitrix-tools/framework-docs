---
title: TabletDataProvider — провайдер полей по ORM-классу
description: Класс Bitrix\Main\Filter\TabletDataProvider строит поля фильтра main.ui.filter по скалярным полям ORM-класса и сам подбирает тип поля.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Filter`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `TabletDataProvider` строит поля фильтра по [ORM-классу](../../orm/entity/index.md). Провайдер перебирает поля ORM-класса, берет из них название и тип, поэтому отдельно описывать каждое поле не нужно.

Провайдер передают в [Filter::__construct](../filter/construct.md), когда список строится запросом к таблице ORM:

```php
$filter = new \Bitrix\Main\Filter\Filter(
    'group_filter',
    new \Bitrix\Main\Filter\TabletDataProvider(
        new \Bitrix\Main\Filter\Settings(['ID' => 'group_filter']),
        \Bitrix\Main\GroupTable::getEntity()
    )
);
```

## Наследование

Класс наследует [DataProvider](../data-provider/index.md) и реализует три его абстрактных метода.

## Методы класса

| Метод | Описание | С версии |
| --- | --- |
| [__construct](construct.md) | Принимает настройки, ORM-класс и правила отбора полей | |

### Чем отличается эта реализация

| Метод | Чем отличается эта реализация |
| --- | --- |
| [getSettings](../data-provider/get-settings.md) | Возвращает настройки, переданные в конструктор |
| [prepareFields](../data-provider/prepare-fields.md) | Возвращает поля, построенные по скалярным полям ORM-класса |
| [prepareFieldData](../data-provider/prepare-field-data.md) | Всегда возвращает `null` |

Защищенные методы `createByField` и `getTypeByField` создают поле по скалярному полю ORM-класса и определяют тип поля фильтра по классу поля ORM. Отдельных страниц у них нет, их работу описывает раздел «Сопоставление типов».

## Как Filter вызывает методы провайдера

| Метод провайдера | Кто вызывает | Зачем |
| --- | --- | --- |
| `getSettings` | `Filter::getValue` | Берет идентификатор настроек, чтобы прочитать сохраненные значения `main.ui.filter` |
| `prepareFields` | `Filter::getFields` | Строит поля по полям ORM-класса |
| `prepareFieldData` | `Field::prepareData`, его вызывает `Field::assemble` | Не вызывается: провайдер не помечает поля как `partial` |

## Сопоставление типов

Метод `getTypeByField` определяет тип поля фильтра по классу поля ORM:

| Класс поля ORM | Тип поля фильтра |
| --- | --- |
| `FloatField`, `IntegerField` | `number` |
| `BooleanField` | `select` |
| `DateField`, `DatetimeField` | `date` |
| Любое другое скалярное поле | `string` |

## Особенности

- В поля попадают только скалярные поля — наследники `Bitrix\Main\ORM\Fields\ScalarField`. Поля-связи и выражения пропускаются.
- Если поле ORM помечено приватным и список `selectFields` не задан, поле в фильтр не попадает. При заданном `selectFields` приватность не проверяется.
- Название поля фильтра — заголовок поля ORM, а если заголовка нет, то имя поля.
- Порядок полей фильтра совпадает с порядком полей ORM-класса, а не с порядком в `selectFields`.
- Метод `prepareFieldData` всегда возвращает `null`, поэтому дополнительные данные и HTML к полям провайдер не добавляет.
- Булево поле ORM-класса получает тип `select`, но вариантов списка у него нет: `prepareFieldData` возвращает `null`, поэтому в массиве поля нет ключа `items`. Варианты «да» и «нет» задает тот, кто выводит фильтр.

## Примеры

**Пример.** Провайдер строит поля по ORM-классу групп. В выборку включены четыре поля, поле `NAME` помечено как поле по умолчанию:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Filter\Settings;
use Bitrix\Main\Filter\TabletDataProvider;
use Bitrix\Main\GroupTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$settings = new Settings(['ID' => 'group_filter']);
$provider = new TabletDataProvider(
    $settings,
    GroupTable::getEntity(),
    ['ID', 'NAME', 'ACTIVE', 'TIMESTAMP_X'],
    ['NAME']
);
$filter = new Filter('group_filter', $provider);

foreach ($filter->getFields() as $id => $field)
{
    echo $id, ': ', $field->getType(), $field->isDefault() ? ', default' : '', PHP_EOL;
}
```

Код выведет:

```text
ID: number
TIMESTAMP_X: date
ACTIVE: select
NAME: string, default
```

Поля идут в порядке ORM-класса, а не в порядке `selectFields`. Тип взят из класса поля ORM, поэтому `ID` стало числом, `TIMESTAMP_X` — датой, а `ACTIVE` — списком.

**Пример.** У поля `ACTIVE` тип `select`, но ключа `items` в массиве нет: провайдер не знает вариантов списка:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Filter\Settings;
use Bitrix\Main\Filter\TabletDataProvider;
use Bitrix\Main\GroupTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$settings = new Settings(['ID' => 'group_filter']);
$provider = new TabletDataProvider($settings, GroupTable::getEntity(), ['ID', 'ACTIVE'], ['ACTIVE']);
$filter = new Filter('group_filter', $provider);

foreach ($filter->getFieldArrays() as $field)
{
    echo $field['id'], ': ', json_encode($field, JSON_UNESCAPED_UNICODE), PHP_EOL;
}
```

Код выведет:

```text
ID: {"id":"ID","name":"ID","type":"number"}
ACTIVE: {"id":"ACTIVE","name":"ACTIVE","type":"select","default":true}
```

## Смотрите также

- [DataProvider](../data-provider/index.md)
- [EntityUFDataProvider](../entity-uf-data-provider/index.md)
- [Filter](../filter/index.md)
- [Settings](../settings/index.md)
