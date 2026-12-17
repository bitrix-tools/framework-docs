---
title: Получить идентификатор фильтра DataProvider::getID
description: Метод DataProvider::getID возвращает идентификатор фильтра из настроек провайдера. Значение берется из метода getSettings и повторяет Settings::getID.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DataProvider::getID` возвращает идентификатор фильтра. Базовый класс берет его из настроек.

Сигнатура метода в классе `Bitrix\Main\Filter\DataProvider`:

```php
public function getID()
```

## Возвращаемое значение

Метод возвращает строку — значение, которое вернул `getSettings()->getID()`.

## Особенности

Метод не кеширует значение: каждый вызов обращается к [getSettings](get-settings.md), а тот — к настройкам провайдера.

Фильтр этот метод не вызывает. Идентификатор фильтра хранит сам класс `Filter`: конструктор получает его первым аргументом, а метод `Filter::getID` возвращает сохраненное значение. Поэтому `DataProvider::getID` — удобный доступ к идентификатору настроек для кода, у которого есть только провайдер, например для проверки, что фильтр построен для нужного списка.

В конструктор `Filter` обычно передают идентификатор из настроек, поэтому оба значения совпадают.

## Примеры

**Пример.** Код сравнивает идентификатор из провайдера и идентификатор, который вернул фильтр:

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

$settings = new Settings(['ID' => 'demo_units_filter']);
$provider = new DemoUnitDataProvider($settings);
$filter = new Filter($provider->getID(), $provider);

echo $provider->getID() . PHP_EOL;
echo $filter->getID() . PHP_EOL;
```

Код выведет:

```text
demo_units_filter
demo_units_filter
```

## Смотрите также

- [DataProvider](index.md)
- [getSettings](get-settings.md)
- [Settings::getID](../settings/get-id.md)
- [Filter::getID](../filter/get-id.md)
