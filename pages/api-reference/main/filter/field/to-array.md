---
title: Перевести поле в массив Field::toArray
description: Метод Field::toArray собирает массив поля для интерфейса фильтра. С параметром lightweight метод возвращает только идентификатор, название и оформление, без данных и сборки частичного поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод переводит поле в массив для интерфейса фильтра.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function toArray(?array $options = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| options | `array` | Настройки сборки. `null` равносилен пустому массиву |

Ключи массива `$options`:

| Ключ | Тип | Описание |
| --- | --- | --- |
| lightweight | `bool` | Вернуть только `id`, `name`, `type`, `default`, `sectionId` и `icon` с пометкой `lightweight` |

## Возвращаемое значение

Метод возвращает ассоциативный массив поля. Обязательные ключи — `id` и `name`, остальные появляются при условиях из таблицы ниже.

| Ключ | Условие |
| --- | --- |
| type | Тип не равен пустой строке `''` |
| default | Флаг по умолчанию включен. Значение всегда `true` |
| sectionId | Идентификатор секции не равен пустой строке `''` |
| icon | Массив параметров значка не пуст |
| lightweight | В настройках передан непустой ключ `lightweight` |
| Ключи данных поля | Массив данных не пуст |
| subtype | Подтип не пустой |
| exclude | Список исключений не пуст |

## Особенности

Ключи массива данных добавляются последними среди основных, поэтому они перекрывают значения `id`, `name` и `type`.

С параметром `lightweight` метод возвращает массив раньше сборки. Частичное поле при этом не собирается: массив содержит только `id`, `name`, оформление и ключ `lightweight`. Ключи данных, `subtype` и `exclude` в такой массив не попадают.

Перед сборкой массива частичное поле собирается методом [assemble](assemble.md). Поэтому вызов `toArray` меняет состояние поля: флаг частичности сбрасывается.

Метод вызывается из [Filter::getFieldArrays](../filter/get-field-arrays.md) — по одному вызову на каждое поле фильтра.

## Примеры

**Пример.** Первое поле собрано полностью, второе — с параметром `lightweight`, третье перекрывает название и тип ключами данных:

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

$field = new Field($provider, 'WEIGHT', [
    'name' => 'Weight',
    'type' => 'list',
    'default' => true,
    'partial' => true,
    'subtype' => 'integer',
    'exclude' => ['0'],
]);
$field->setSectionId('main');
$field->setIconParams(['url' => '/images/weight.svg', 'title' => 'Weight']);

echo json_encode($field->toArray(), JSON_UNESCAPED_UNICODE) . PHP_EOL;
echo json_encode($field->toArray(['lightweight' => true]), JSON_UNESCAPED_UNICODE) . PHP_EOL;

$override = new Field($provider, 'NAME', [
    'name' => 'Name',
    'type' => 'string',
    'data' => ['name' => 'Overridden', 'type' => 'number'],
]);
echo json_encode($override->toArray(), JSON_UNESCAPED_UNICODE) . PHP_EOL;
```

Код выведет:

```text
{"id":"WEIGHT","name":"Weight","type":"list","default":true,"sectionId":"main","icon":{"url":"\/images\/weight.svg","title":"Weight"},"items":{"1":"kilogram","1000":"ton"},"html":"<span class=\"hint\">Weight in kilograms<\/span>","subtype":"integer","exclude":["0"]}
{"id":"WEIGHT","name":"Weight","type":"list","default":true,"sectionId":"main","icon":{"url":"\/images\/weight.svg","title":"Weight"},"lightweight":true}
{"id":"NAME","name":"Overridden","type":"number"}
```

## Смотрите также

- [Field](index.md)
- [assemble](assemble.md)
- [isPartial](is-partial.md)
- [Filter::getFieldArrays](../filter/get-field-arrays.md)
