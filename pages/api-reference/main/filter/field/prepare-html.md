---
title: Получить HTML поля Field::prepareHtml
description: Метод Field::prepareHtml возвращает HTML поля — результат метода prepareFieldHtml провайдера данных. Поле передает провайдеру самого себя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает HTML поля. Работу выполняет провайдер данных.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function prepareHtml()
```

## Возвращаемое значение

Метод возвращает строку — значение, которое вернул [DataProvider::prepareFieldHtml](../data-provider/prepare-field-html.md).

## Особенности

Поле передает провайдеру себя, поэтому провайдер может проверить идентификатор, тип и данные поля и вернуть разную разметку для разных полей.

Метод не кеширует результат: каждый вызов обращается к провайдеру заново.

Метод вызывается из [assemble](assemble.md) — только для частичного поля и только когда провайдер вернул непустой массив данных. Результат попадает в массив поля ключом `html`, если строка не пустая.

## Примеры

**Пример.** Провайдер возвращает подсказку для поля `WEIGHT`:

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
        return null;
    }

    public function prepareFieldHtml(Field $field)
    {
        return '<span class="hint">Weight in kilograms</span>';
    }
}

$provider = new DemoFieldDataProvider(new Settings(['ID' => 'field_demo']));
$field = new Field($provider, 'WEIGHT', ['name' => 'Weight']);

echo $field->prepareHtml() . PHP_EOL;
```

Код выведет:

```text
<span class="hint">Weight in kilograms</span>
```

## Смотрите также

- [Field](index.md)
- [assemble](assemble.md)
- [toArray](to-array.md)
- [DataProvider::prepareFieldHtml](../data-provider/prepare-field-html.md)
