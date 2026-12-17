---
title: DataProvider — базовый класс провайдера полей фильтра
description: Абстрактный класс Bitrix\Main\Filter\DataProvider задает контракт провайдера данных для фильтра main.ui.filter. Filter собирает по провайдеру поля и готовит по ним значения для getList.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Filter`

**Модуль:** `main` — подключать отдельно не нужно

**Абстрактный класс**

{% endnote %}

## Когда использовать

Класс `DataProvider` — контракт провайдера данных для [Filter](../filter/index.md). Провайдер описывает поля фильтра `main.ui.filter` и правила подготовки значений. Сам он ничего не выбирает: его методы вызывает фильтр, а значения уходят в `getList` той выборки, для которой построен фильтр.

Свой провайдер наследуют, когда страница или компонент строит фильтр вручную — через конструктор [Filter::__construct](../filter/construct.md). Наследник реализует три абстрактных метода:

- [getSettings](get-settings.md) — возвращает настройки фильтра,
- [prepareFields](prepare-fields.md) — возвращает список полей,
- [prepareFieldData](prepare-field-data.md) — возвращает дополнительные данные поля.

Остальные методы базовый класс реализует сам, и наследник переопределяет их только при необходимости.

Готовые провайдеры в ядре:

| Класс | Модуль | Назначение |
| --- | --- | --- |
| `Bitrix\Main\Filter\EntityDataProvider` | `main` | Абстрактный наследник. Берет название поля из `getFieldName`, а метод [createField](#create-field) подставляет его в имя поля |
| [EntityUFDataProvider](../entity-uf-data-provider/index.md) | `main` | Строит поля по пользовательским полям объекта |
| [TabletDataProvider](../tablet-data-provider/index.md) | `main` | Строит поля по полям ORM-класса |
| [UserDataProvider](../user-data-provider/index.md) | `main` | Поля фильтра списка сотрудников |

Модули наследуют `DataProvider` и его наследников для своих списков, например `Bitrix\Crm\Filter\DealDataProvider`, `Bitrix\Iblock\Filter\DataProvider\ElementDataProvider`, `Bitrix\Catalog\Filter\DataProvider\DocumentDataProvider`, `Bitrix\Intranet\User\Filter\Provider\IntranetUserDataProvider`.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getSettings](get-settings.md) | Возвращает настройки фильтра. Абстрактный метод | |
| [getID](get-id.md) | Возвращает идентификатор фильтра из настроек | |
| [prepareFields](prepare-fields.md) | Возвращает список полей фильтра. Абстрактный метод | |
| [prepareFieldData](prepare-field-data.md) | Возвращает дополнительные данные поля. Абстрактный метод | |
| [prepareFieldHtml](prepare-field-html.md) | Возвращает HTML, который добавляется к данным поля | |
| [prepareListFilterParam](prepare-list-filter-param.md) | Меняет условие одного поля в массиве фильтра | |
| [prepareFilterValue](prepare-filter-value.md) | Готовит весь массив значений фильтра | |
| `createField` | Создает объект поля [Field](../field/index.md). Защищенный метод, в справочнике отдельной страницы нет | |

### Метод createField {#create-field}

Защищенный метод создает поле фильтра и подставляет идентификатор в имя поля, если вызывающий код не передал ключ `name`:

```php
protected function createField($fieldID, ?array $params = null)
{
    if (!is_array($params))
    {
        $params = [];
    }

    if (!isset($params['name']))
    {
        $params['name'] = $fieldID;
    }

    return new Field($this, $fieldID, $params);
}
```

Наследник `Bitrix\Main\Filter\EntityDataProvider` переопределяет метод и подставляет в `name` локализованное название из `getFieldName`.

## Как Filter вызывает методы провайдера

| Метод провайдера | Кто вызывает | Зачем |
| --- | --- | --- |
| `getSettings` | `Filter::getValue` | Берет идентификатор настроек, чтобы прочитать сохраненные значения `main.ui.filter` |
| `prepareFields` | `Filter::getFields` | Строит поля основного провайдера и дополнительных провайдеров |
| `prepareFieldData` | `Field::prepareData`, его вызывает `Field::assemble` | Дозаполняет поле с параметром `partial` |
| `prepareFieldHtml` | `Field::prepareHtml`, его вызывает `Field::assemble` | Добавляет HTML к данным поля |
| `prepareListFilterParam` | `Filter::prepareListFilterParams` | Меняет условие одного поля |
| `prepareFilterValue` | `Filter::prepareFilterValue`, его вызывает `Filter::getValue` | Меняет весь массив значений |

Метод `getID` класса `Filter` провайдер не вызывает: он возвращает идентификатор, который передали в конструктор фильтра.

## Примеры

**Пример.** Провайдер описывает два поля. Поле `WEIGHT` объявлено частичным, поэтому данные и HTML подставляет [prepareFieldData](prepare-field-data.md) и [prepareFieldHtml](prepare-field-html.md). Метод [prepareListFilterParam](prepare-list-filter-param.md) меняет условие поля `NAME` на поиск по подстроке:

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
            'NAME' => $this->createField('NAME', ['name' => 'Name', 'default' => true]),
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

    public function prepareFieldHtml(Field $field)
    {
        return $field->getId() === 'WEIGHT' ? '<span class="hint">Weight in kilograms</span>' : '';
    }

    public function prepareListFilterParam(array &$filter, $fieldID)
    {
        if ($fieldID === 'NAME' && isset($filter['NAME']))
        {
            $filter['%NAME'] = $filter['NAME'];
            unset($filter['NAME']);
        }
    }
}

$settings = new Settings(['ID' => 'demo_units_filter']);
$filter = new Filter($settings->getID(), new DemoUnitDataProvider($settings));

$value = $filter->getValue([
    'NAME' => 'kilo',
    'FILTER_APPLIED' => true,
]);

echo json_encode([
    'fields' => $filter->getFieldArrays(),
    'value' => $value,
], JSON_UNESCAPED_UNICODE) . PHP_EOL;
```

Код выведет:

```text
{"fields":[{"id":"NAME","name":"Name","default":true},{"id":"WEIGHT","name":"Weight","type":"list","items":{"1":"kilogram","1000":"ton"},"html":"<span class=\"hint\">Weight in kilograms<\/span>"}],"value":{"%NAME":"kilo"}}
```

Ключ `items` и `html` появились у поля `WEIGHT`, потому что фильтр собрал поле, помеченное как `partial`. Служебный ключ `FILTER_APPLIED` в значения не попал, а условие `NAME` стало поиском по подстроке.

## Смотрите также

- [Filter](../filter/index.md)
- [Filter::getFields](../filter/get-fields.md)
- [Filter::getValue](../filter/get-value.md)
- [Settings](../settings/index.md)
