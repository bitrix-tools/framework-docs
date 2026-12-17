---
title: Field — поле фильтра
description: Класс Bitrix\Main\Filter\Field описывает одно поле фильтра main.ui.filter — идентификатор, название, тип, данные и флаги. Провайдер создает поля методом createField, а Filter получает их массивы через toArray.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Filter`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Field` — одно поле фильтра `main.ui.filter`. Объект хранит идентификатор поля, название, тип, флаги «поле по умолчанию» и «частичное поле», дополнительные данные, идентификатор секции, параметры значка, подтип и список исключаемых ключей.

Поля обычно создает провайдер данных: метод [DataProvider::prepareFields](../data-provider/prepare-fields.md) возвращает массив таких объектов, а создает их защищенный метод [DataProvider::createField](../data-provider/index.md#create-field). Дальше с полями работает [Filter](../filter/index.md): [getFields](../filter/get-fields.md) собирает их по провайдерам, [getFieldArrays](../filter/get-field-arrays.md) переводит каждое поле в массив методом [toArray](to-array.md).

Конструктор `Field` открытый, поэтому поле можно создать в собственном коде подготовки данных, минуя `createField`. Провайдер при этом все равно нужен: он приходит первым аргументом конструктора и отвечает за данные и HTML частичного поля.

Класс не обращается к базе данных и не читает настройки фильтра. Все значения он получает из конструктора и сеттеров.

## Конструктор

```php
public function __construct(DataProvider $dataProvider, $id, ?array $params = null)
```

Параметры конструктора описаны на странице [Field::__construct](construct.md). Ключи массива `$params`: `name`, `type`, `default`, `partial`, `data`, `subtype`, `exclude`. Значения сохраняются как есть, без приведения к типам. Идентификатор секции и параметры значка задаются отдельно — методами [setSectionId](set-section-id.md) и [setIconParams](set-icon-params.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает поле и сохраняет переданные значения | |
| [getDataProvider](get-data-provider.md) | Возвращает провайдер данных поля | |
| [setDataProvider](set-data-provider.md) | Заменяет провайдер данных поля | |
| [prepareHtml](prepare-html.md) | Возвращает HTML поля из провайдера | |
| [getId](get-id.md) | Возвращает идентификатор поля | |
| [setID](set-id.md) | Устанавливает идентификатор поля | |
| [getName](get-name.md) | Возвращает название поля | |
| [setName](set-name.md) | Устанавливает название поля | |
| [getType](get-type.md) | Возвращает тип поля | |
| [setType](set-type.md) | Устанавливает тип поля | |
| [isDefault](is-default.md) | Сообщает, поле ли это по умолчанию | |
| [markAsDefault](mark-as-default.md) | Отмечает поле как поле по умолчанию | |
| [isPartial](is-partial.md) | Сообщает, частичное ли это поле | |
| [getData](get-data.md) | Возвращает дополнительные данные поля | |
| [getDataItem](get-data-item.md) | Возвращает один элемент данных поля | |
| [getSectionId](get-section-id.md) | Возвращает идентификатор секции | |
| [setSectionId](set-section-id.md) | Устанавливает идентификатор секции | |
| [getIconParams](get-icon-params.md) | Возвращает параметры значка | |
| [setIconParams](set-icon-params.md) | Устанавливает параметры значка | |
| [assemble](assemble.md) | Собирает данные и HTML частичного поля | |
| [toArray](to-array.md) | Переводит поле в массив для интерфейса | |
| [getSubtype](get-subtype.md) | Возвращает подтип поля | |
| [setSubtype](set-subtype.md) | Устанавливает подтип поля | |

## Массив поля

Метод [toArray](to-array.md) собирает массив из значений объекта. Ключи идут в таком порядке:

| Ключ | Источник | Когда попадает в массив |
| --- | --- | --- |
| `id` | Идентификатор поля | Всегда |
| `name` | Название поля | Всегда |
| `type` | Тип поля | Если тип не равен пустой строке `''` |
| `default` | Флаг поля по умолчанию | Если флаг включен. Значение всегда `true` |
| `sectionId` | Идентификатор секции | Если он не равен пустой строке `''` |
| `icon` | Параметры значка | Если массив параметров не пуст |
| Остальные ключи | Массив данных поля | Если массив данных не пуст |
| `subtype` | Подтип поля | Если подтип не пустой |
| `exclude` | Список исключаемых ключей | Если список не пуст |

Ключи из массива данных идут после `icon` и могут перекрыть значения `id`, `name` и `type`: массив данных добавляется последним. У частичного поля данные и HTML собираются перед сборкой массива, у поля с параметром `lightweight` — нет.

## Примеры

**Пример.** Два поля созданы конструктором, без метода `createField` провайдера. Поле `NAME` обычное, поле `WEIGHT` частичное: его данные и HTML подставляет провайдер, а идентификатор секции задан сеттером:

```php
<?php
use Bitrix\Main\Filter\DataProvider;
use Bitrix\Main\Filter\Field;
use Bitrix\Main\Filter\Settings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoFieldDataProvider extends DataProvider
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
        return [];
    }

    public function prepareFieldData($fieldID)
    {
        return ['items' => ['1' => 'kilogram', '1000' => 'ton']];
    }

    public function prepareFieldHtml(Field $field)
    {
        return '<span class="hint">Weight in kilograms</span>';
    }
}

$provider = new DemoFieldDataProvider(new Settings(['ID' => 'field_demo']));

$name = new Field($provider, 'NAME', ['name' => 'Name', 'default' => true]);
$weight = new Field($provider, 'WEIGHT', [
    'name' => 'Weight',
    'type' => 'list',
    'partial' => true,
    'subtype' => 'integer',
]);
$weight->setSectionId('main');

echo json_encode([$name->toArray(), $weight->toArray()], JSON_UNESCAPED_UNICODE) . PHP_EOL;
```

Код выведет:

```text
[{"id":"NAME","name":"Name","default":true},{"id":"WEIGHT","name":"Weight","type":"list","sectionId":"main","items":{"1":"kilogram","1000":"ton"},"html":"<span class=\"hint\">Weight in kilograms<\/span>","subtype":"integer"}]
```

У поля `NAME` нет ключей `type` и `sectionId`: тип остался пустой строкой, а секцию не задавали. У поля `WEIGHT` появились `items` и `html` — их вернул провайдер, потому что поле частичное.

## Смотрите также

- [DataProvider](../data-provider/index.md)
- [Filter](../filter/index.md)
- [Filter::getFieldArrays](../filter/get-field-arrays.md)
- [toArray](to-array.md)
