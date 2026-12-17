---
title: EntityUFDataProvider — провайдер полей по пользовательским полям
description: Класс Bitrix\Main\Filter\EntityUFDataProvider строит поля фильтра main.ui.filter по пользовательским полям объекта и подбирает тип поля по типу пользовательского поля.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Filter`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `EntityUFDataProvider` строит поля фильтра по пользовательским полям объекта. Провайдер читает описание полей через `$USER_FIELD_MANAGER`, поэтому отдельно описывать каждое поле не нужно: достаточно знать идентификатор объекта пользовательских полей.

Провайдер передают в [Filter::__construct](../filter/construct.md) как основной или как дополнительный провайдер — так делает фабрика фабрик фильтров [Bitrix\Main\Filter\Factory](../factory/index.md), когда добавляет к фильтру пользовательские поля:

```php
$filter = new \Bitrix\Main\Filter\Filter(
    'demo_filter',
    $mainProvider,
    [new \Bitrix\Main\Filter\EntityUFDataProvider($ufSettings)]
);
```

## Наследование

Класс наследует [DataProvider](../data-provider/index.md) и реализует его абстрактные методы по пользовательским полям объекта.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Принимает настройки ORM-класса и требует `EntitySettings`, а не базовый `Settings` | |
| [getUserFieldEntityID](get-user-field-entity-id.md) | Возвращает идентификатор объекта пользовательских полей | |
| [getUfReserved](get-uf-reserved.md) | Возвращает коды полей, которые исключаются из фильтра | |

### Чем отличается эта реализация

| Метод | Чем отличается эта реализация |
| --- | --- |
| [getSettings](../data-provider/get-settings.md) | Возвращает `EntitySettings` |
| [prepareFields](../data-provider/prepare-fields.md) | Возвращает поля по пользовательским полям объекта, пропускает поля без показа в фильтре и файловые поля, тип поля подбирает по типу пользовательского поля |
| [prepareFieldData](../data-provider/prepare-field-data.md) | Данные зависят от типа пользовательского поля: варианты списка, параметры диалога выбора. Для остальных типов возвращает `null` |

Защищенные методы `createField`, `getUserFields` и `postFilterFields` создают поле фильтра, читают описание полей с кешем и удаляют из списка исключенные поля. Отдельных страниц у них нет, их работу описывает раздел «Особенности».

## Как Filter вызывает методы провайдера

| Метод провайдера | Кто вызывает | Зачем |
| --- | --- | --- |
| `getSettings` | `Filter::getValue` | Берет идентификатор настроек, чтобы прочитать сохраненные значения `main.ui.filter` |
| `prepareFields` | `Filter::getFields` — для основного провайдера и для дополнительного | Строит поля по пользовательским полям объекта |
| `prepareFieldData` | `Field::prepareData`, его вызывает `Field::assemble` | Дозаполняет поле, помеченное как `partial` |

## Типы пользовательских полей

Метод [prepareFields](../data-provider/prepare-fields.md) подбирает тип поля фильтра по идентификатору типа пользовательского поля:

| Тип пользовательского поля | Тип поля фильтра | Дополнительно |
| --- | --- | --- |
| `employee` | `entity_selector` | Поле частичное, подтип `employee` |
| `string`, `url`, `address`, `money` | `text` | Условия «пусто» и «не пусто» |
| `integer`, `double` | `number` | Условия «пусто» и «не пусто» |
| `boolean` | `checkbox` | Числовое значение |
| `date`, `datetime` | `date` | Для `datetime` включается время, условия «пусто» и «не пусто» |
| `enumeration`, `crm_status` с показом в диалоге | `entity_selector` | Поле частичное |
| `enumeration`, `crm_status`, `iblock_element`, `iblock_section` | `list` | Поле частичное, варианты подставляет [prepareFieldData](../data-provider/prepare-field-data.md) |
| `crm` | `dest_selector` | Поле частичное |
| Остальные типы | `custom` | Пустое значение |

## Особенности

- Поля, у которых показ в фильтре выключен, в список не попадают. Так же пропускаются поля с базовым типом `file`.
- Название поля берется из `LIST_FILTER_LABEL`, затем из `LIST_COLUMN_LABEL`, затем из `EDIT_FORM_LABEL`. Если все они пусты, берется код поля.
- Описание полей читается один раз на хит и кешируется по идентификатору объекта. Кеш общий для всех провайдеров, поэтому список полей у второго провайдера с тем же объектом и другим набором исключений остается таким, каким его вернул первый провайдер.
- Защищенный метод `createField` переопределен и создает поле без подстановки идентификатора в `name`. Поэтому провайдер всегда передает название поля сам.
- Для полей `iblock_element` и `iblock_section` в варианты списка попадает не больше 500 записей.

## Примеры

**Пример.** Провайдер строит поля по пользовательским полям объекта `COWORK_DEMO`. Пример создает временное поле, выводит поля фильтра и удаляет поле:

```php
<?php
use Bitrix\Main\Filter\EntitySettings;
use Bitrix\Main\Filter\EntityUFDataProvider;
use Bitrix\Main\Filter\Filter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitEntitySettings extends EntitySettings
{
    public function __construct()
    {
        parent::__construct(['ID' => 'cowork_demo_filter']);
    }

    public function getEntityTypeName()
    {
        return 'COWORK_DEMO';
    }

    public function getUserFieldEntityID()
    {
        return 'COWORK_DEMO';
    }
}

$entity = new CUserTypeEntity();
$fieldId = $entity->Add([
    'ENTITY_ID' => 'COWORK_DEMO',
    'FIELD_NAME' => 'UF_COWORK_WEIGHT',
    'USER_TYPE_ID' => 'integer',
    'MANDATORY' => 'N',
    'SHOW_FILTER' => 'S',
    'EDIT_FORM_LABEL' => ['ru' => 'Вес', 'en' => 'Weight'],
    'LIST_COLUMN_LABEL' => ['ru' => 'Вес', 'en' => 'Weight'],
]);

try
{
    $provider = new EntityUFDataProvider(new DemoUnitEntitySettings());
    $filter = new Filter('cowork_demo_filter', $provider);

    foreach ($filter->getFields() as $id => $field)
    {
        echo $id, ': ', $field->getType(), ', ', $field->getName(), PHP_EOL;
    }
}
finally
{
    if ($fieldId)
    {
        $entity->Delete($fieldId);
    }
}
```

Код выведет:

```text
UF_COWORK_WEIGHT: number, Вес
```

## Смотрите также

- [EntitySettings](../entity-settings/index.md)
- [EntitySettings::getUserFieldEntityID](../entity-settings/get-user-field-entity-id.md)
- [DataProvider](../data-provider/index.md)
- [Filter::__construct](../filter/construct.md)
