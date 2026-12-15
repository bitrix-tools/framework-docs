---
title: Получить идентификатор фильтра Filter::getID
description: Метод Filter::getID возвращает идентификатор фильтра, который передали в конструктор. Его передают в параметр FILTER_ID компонента main.ui.filter.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Filter::getID` возвращает идентификатор фильтра, который передали в [конструктор](construct.md). Значение передают в параметр `FILTER_ID` компонента `main.ui.filter`.

Сигнатура метода в классе `Bitrix\Main\Filter\Filter`:

```php
function getID()
```

## Возвращаемое значение

Метод возвращает идентификатор фильтра — строку `string`.

## Особенности

Метод [getValue](get-value.md) читает значения через `Options` с идентификатором из настроек основного провайдера, а не с результатом `getID`. Если идентификаторы различаются, задайте в настройках провайдера тот же идентификатор, что у фильтра.

## Примеры

**Пример.** Код создает фильтр и выводит его идентификатор:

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
        return [];
    }

    public function prepareFieldData($fieldID)
    {
        return null;
    }
}

$settings = new Settings(['ID' => 'units_filter']);
$filter = new Filter($settings->getID(), new DemoUnitDataProvider($settings));

echo $filter->getID();
```

Код выведет `units_filter`.

## Смотрите также

- [Filter::getFieldArrays](get-field-arrays.md)
- [Options::getId](../../ui/filter/options/get-id.md)
