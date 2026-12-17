---
title: Собрать частичное поле Field::assemble
description: Метод Field::assemble заменяет данные частичного поля результатом prepareFieldData провайдера и добавляет к ним HTML из prepareHtml. После сборки флаг частичности сбрасывается.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод собирает данные частичного поля и добавляет к ним HTML.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function assemble()
```

## Возвращаемое значение

Метод не возвращает значение. Данные поля читают методом [getData](get-data.md).

## Особенности

Метод работает только с полем, у которого включен флаг `partial`. У обычного поля первый же шаг выходит из метода, ничего не меняя.

Данные поля заменяются целиком результатом `prepareData`: массив из ключа `data` в конструкторе теряется.

Метод `prepareData` — защищенный. Провайдеру он передает идентификатор поля: `return $this->dataProvider->prepareFieldData($this->id);`. Само поле провайдер получает только в `prepareFieldHtml`.

Ключ `html` добавляется, только если провайдер вернул непустую строку и данные поля — массив. Если провайдер вернул `null`, ключа `html` не будет, а данные поля станут `null`.

После сборки флаг частичности сбрасывается. Поэтому повторный вызов метода ничего не делает, а метод [isPartial](is-partial.md) возвращает `false`.

Метод вызывается из [toArray](to-array.md): перед сборкой массива поля `toArray` вызывает `assemble`. Поле с параметром `lightweight` в этот момент возвращает массив раньше, поэтому сборка не выполняется.

## Примеры

**Пример.** Поле объявлено частичным и получило в конструкторе заведомо устаревшие данные. После сборки данные приходят от провайдера, а повторный вызов ничего не меняет:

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
    'partial' => true,
    'data' => ['items' => ['stale']],
]);

echo json_encode($field->getData(), JSON_UNESCAPED_UNICODE) . PHP_EOL;

$field->assemble();
echo json_encode($field->getData(), JSON_UNESCAPED_UNICODE) . PHP_EOL;
var_dump($field->isPartial());

$field->assemble();
echo json_encode($field->getData(), JSON_UNESCAPED_UNICODE) . PHP_EOL;
```

Код выведет:

```text
{"items":["stale"]}
{"items":{"1":"kilogram","1000":"ton"},"html":"<span class=\"hint\">Weight in kilograms<\/span>"}
bool(false)
{"items":{"1":"kilogram","1000":"ton"},"html":"<span class=\"hint\">Weight in kilograms<\/span>"}
```

## Смотрите также

- [Field](index.md)
- [isPartial](is-partial.md)
- [prepareHtml](prepare-html.md)
- [toArray](to-array.md)
