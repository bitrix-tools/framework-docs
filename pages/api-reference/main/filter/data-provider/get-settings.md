---
title: Получить настройки DataProvider::getSettings
description: Абстрактный метод DataProvider::getSettings возвращает объект Settings с идентификатором фильтра. Filter берет из настроек идентификатор, чтобы прочитать значения main.ui.filter.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DataProvider::getSettings` возвращает настройки фильтра. В базовом классе метод объявлен абстрактным, поэтому наследник обязан его реализовать.

Сигнатура метода в классе `Bitrix\Main\Filter\DataProvider`:

```php
abstract public function getSettings();
```

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Filter\Settings` или его наследника. Настройки хранят идентификатор фильтра, а наследники добавляют свои параметры.

## Особенности

Настройки нужны фильтру как источник идентификатора. Метод [Filter::getValue](../filter/get-value.md) вызывает `getSettings` всегда, даже когда значения фильтра передали аргументом. По идентификатору фильтр читает сохраненные значения компонента `main.ui.filter`.

Идентификатор из настроек возвращает метод [getID](get-id.md).

Наследники сохраняют объект настроек в конструкторе. Так делают [Bitrix\Main\Filter\UserDataProvider](../user-data-provider/index.md) и [Bitrix\Main\Filter\EntityUFDataProvider](../entity-uf-data-provider/index.md): конструктор принимает настройки и записывает их в защищенное свойство `settings`.

## Примеры

**Пример.** Провайдер хранит настройки в конструкторе и возвращает их методом `getSettings`:

```php
<?php
use Bitrix\Main\Filter\DataProvider;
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

$provider = new DemoUnitDataProvider(new Settings(['ID' => 'demo_units_filter']));

echo get_class($provider->getSettings()) . PHP_EOL;
echo $provider->getSettings()->getID() . PHP_EOL;
```

Код выведет:

```text
Bitrix\Main\Filter\Settings
demo_units_filter
```

## Смотрите также

- [DataProvider](index.md)
- [getID](get-id.md)
- [Settings](../settings/index.md)
- [Filter::getValue](../filter/get-value.md)
