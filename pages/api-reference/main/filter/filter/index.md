---
title: Filter — поля и значения фильтра main.ui.filter
description: Класс Bitrix\Main\Filter\Filter собирает поля фильтра main.ui.filter из провайдеров данных и превращает выбранные пользователем значения в фильтр для getList.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Filter`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Filter` — серверная часть фильтра компонента `main.ui.filter`. Объект фильтра решает две задачи:

- собирает описание полей для параметров компонента — `FILTER_ID` из [getID](get-id.md) и `FILTER` из [getFieldArrays](get-field-arrays.md),
- превращает значения, которые пользователь выбрал в фильтре, в массив для `getList` методом [getValue](get-value.md).

Провайдер данных — наследник абстрактного класса [DataProvider](../data-provider/index.md) — описывает поля фильтра. Провайдер возвращает поля объектами [Field](../field/index.md) и может переписать условия под свою выборку. Провайдер [UserDataProvider](../user-data-provider/index.md) описывает поля пользователя. Класс `Bitrix\Main\Filter\EntityDataProvider` — базовый для провайдеров, которые берут названия полей из языковых файлов.

Класс [UI\Filter\Options](../../ui/filter/options/index.md) читает и сохраняет настройки фильтра пользователя. Метод `getValue` без аргумента берет значения через него. Если страница не строит провайдер данных, значения фильтра читают напрямую через `Options`.

Подробнее о компоненте — в статье [Фильтр main.ui.filter](../../../../ui/main-ui-filter.md).

### Откуда берется фильтр {#source}

Фильтр создают конструктором [__construct](construct.md) с основным провайдером и, при необходимости, списком дополнительных. Компонент `catalog.store.admin_list` передает только основной провайдер, список элементов модуля RPA — основной провайдер и провайдер пользовательских полей.

Статический метод [Factory::createEntityFilter](../factory/create-entity-filter.md) создает фильтр по типу объекта. Фабрики для типов объектов возвращают обработчики события `OnBuildFilterFactoryMethods` в параметре `callbacks`. Модуль `main` регистрирует фабрику для типа `USER`, она создает фильтр с провайдерами [UserDataProvider](../user-data-provider/index.md) и `UserUFDataProvider`. Для типа без фабрики метод выбрасывает `Bitrix\Main\NotSupportedException`.

Грид [Grid](../../grid/grid/index.md) получает фильтр из защищенного метода `createFilter` и в методе `getOrmFilter` вызывает [getValue](get-value.md). Действия панели получают фильтр грида в методе [processRequest](../../grid/panel/action/action/process-request.md).

### Свой провайдер данных {#data-provider}

Провайдер наследует [DataProvider](../data-provider/index.md) и реализует три абстрактных метода:

- `getSettings()` — возвращает объект `Bitrix\Main\Filter\Settings`. Конструктор настроек принимает массив с ключом `ID` и выбрасывает `Bitrix\Main\ArgumentException`, если ключа нет или он пустой,
- `prepareFields()` — возвращает массив полей [Field](../field/index.md) с идентификаторами полей в ключах. Защищенный метод `createField($fieldID, $params)` создает поле,
- `prepareFieldData($fieldID)` — возвращает дополнительные данные поля, например варианты списка, или `null`. Его вызывает поле с параметром `partial`, когда собирает свой массив в [Field::toArray](../field/to-array.md), например при вызове [getFieldArrays](get-field-arrays.md).

Провайдер может переопределить методы, которые фильтр вызывает при подготовке значений:

- `prepareListFilterParam(array &$filter, $fieldID)` — меняет условие одного поля в массиве фильтра. Его вызывает [prepareListFilterParams](prepare-list-filter-params.md),
- `prepareFilterValue(array $rawFilterValue): array` — возвращает подготовленный массив значений. Его вызывает [getValue](get-value.md).

В базовом классе оба метода ничего не меняют.

**Пример.** Провайдер описывает два поля фильтра единиц измерения:

```php
use Bitrix\Main\Filter\DataProvider;
use Bitrix\Main\Filter\Settings;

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
        ];
    }

    public function prepareFieldData($fieldID)
    {
        return null;
    }
}
```

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает фильтр с идентификатором и провайдерами данных | |
| [getID](get-id.md) | Возвращает идентификатор фильтра | |
| [getFields](get-fields.md) | Возвращает поля фильтра из всех провайдеров | |
| [getField](get-field.md) | Возвращает поле по идентификатору | |
| [getDefaultFieldIDs](get-default-field-ids.md) | Возвращает идентификаторы полей, которые фильтр показывает по умолчанию | |
| [getFieldArrays](get-field-arrays.md) | Возвращает поля массивами для параметра `FILTER` компонента | |
| [getEntityDataProvider](get-entity-data-provider.md) | Возвращает основной провайдер данных | |
| [prepareListFilterParams](prepare-list-filter-params.md) | Передает условия фильтра основному провайдеру для подготовки | |
| [getValue](get-value.md) | Возвращает значения фильтра, подготовленные для `getList` | |

## Наследники

Модули наследуют класс для своих списков, например `Bitrix\Crm\Filter\Filter`, `Bitrix\Catalog\Filter\ProductFilter`, `Bitrix\Intranet\User\Filter\UserFilter`.

## Примеры

**Пример.** Код создает фильтр с провайдером единиц измерения, собирает параметры компонента и готовит значения для выборки:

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
        ];
    }

    public function prepareFieldData($fieldID)
    {
        return null;
    }
}

$settings = new Settings(['ID' => 'units_filter']);
$filter = new Filter($settings->getID(), new DemoUnitDataProvider($settings));

$componentParams = [
    'FILTER_ID' => $filter->getID(),
    'FILTER' => $filter->getFieldArrays(),
];

$value = $filter->getValue([
    'FIND' => 'kilo',
    'WEIGHT_numsel' => 'more',
    'WEIGHT_from' => '10',
    '>WEIGHT' => '10',
]);

echo count($componentParams['FILTER']) . ' ' . json_encode($value);
```

Код выведет `2 {">WEIGHT":"10"}`.

## Смотрите также

- [UI\Filter\Options](../../ui/filter/options/index.md)
- [Grid\Options](../../grid/options/index.md)
- [Фильтр main.ui.filter](../../../../ui/main-ui-filter.md)
