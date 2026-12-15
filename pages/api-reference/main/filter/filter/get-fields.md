---
title: Получить поля фильтра Filter::getFields
description: Метод Filter::getFields возвращает поля фильтра из основного и дополнительных провайдеров данных и запоминает их.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Filter::getFields` возвращает поля фильтра. Метод запрашивает поля у основного провайдера, затем у дополнительных, и объединяет массивы.

Сигнатура метода в классе `Bitrix\Main\Filter\Filter`:

```php
public function getFields()
```

## Возвращаемое значение

Метод возвращает массив объектов `Bitrix\Main\Filter\Field`. Ключи массива — те, что вернул метод `prepareFields` провайдера, обычно идентификаторы полей. Сначала идут поля основного провайдера, затем поля дополнительных в том порядке, в котором их передали в конструктор.

## Особенности

- Метод запрашивает поля у провайдеров один раз и запоминает результат. Следующие вызовы возвращают тот же массив.
- Метод объединяет массивы оператором `+=`. Если дополнительный провайдер вернул поле с ключом, который уже есть, метод оставляет первое поле.

## Примеры

**Пример.** Основной и дополнительный провайдеры возвращают поле `NAME`. Код выводит ключи полей и название поля `NAME`:

```php
<?php
use Bitrix\Main\Filter\DataProvider;
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Filter\Settings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitDataProvider extends DataProvider
{
    public function __construct(private Settings $settings, private array $names)
    {
    }

    public function getSettings()
    {
        return $this->settings;
    }

    public function prepareFields()
    {
        $fields = [];
        foreach ($this->names as $id => $name)
        {
            $fields[$id] = $this->createField($id, ['name' => $name]);
        }

        return $fields;
    }

    public function prepareFieldData($fieldID)
    {
        return null;
    }
}

$settings = new Settings(['ID' => 'units_filter']);
$filter = new Filter(
    'units_filter',
    new DemoUnitDataProvider($settings, ['NAME' => 'Name', 'WEIGHT' => 'Weight']),
    [new DemoUnitDataProvider($settings, ['NAME' => 'Other name', 'UF_COLOR' => 'Color'])]
);

$fields = $filter->getFields();

echo implode(', ', array_keys($fields)) . ' / ' . $fields['NAME']->getName();
```

Код выведет `NAME, WEIGHT, UF_COLOR / Name`.

## Смотрите также

- [Filter::getField](get-field.md)
- [Filter::getFieldArrays](get-field-arrays.md)
- [Filter::getDefaultFieldIDs](get-default-field-ids.md)
