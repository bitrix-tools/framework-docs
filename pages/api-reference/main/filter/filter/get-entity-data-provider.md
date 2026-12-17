---
title: Получить основной провайдер Filter::getEntityDataProvider
description: Метод Filter::getEntityDataProvider возвращает основной провайдер данных, который передали в конструктор фильтра.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Filter::getEntityDataProvider` возвращает основной провайдер данных, который передали в [конструктор](construct.md). Метод не возвращает дополнительные провайдеры.

Сигнатура метода в классе `Bitrix\Main\Filter\Filter`:

```php
public function getEntityDataProvider()
```

## Возвращаемое значение

Метод возвращает объект [DataProvider](../data-provider/index.md). Через него получают настройки провайдера методом `getSettings` и идентификатор методом `getID`.

## Примеры

**Пример.** Код получает основной провайдер и выводит его класс и идентификатор настроек:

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
$filter = new Filter('units_filter', new DemoUnitDataProvider($settings));

$provider = $filter->getEntityDataProvider();

echo get_class($provider) . ' ' . $provider->getID();
```

Код выведет `DemoUnitDataProvider units_filter`.

## Смотрите также

- [Filter::__construct](construct.md)
- [Filter::getValue](get-value.md)
