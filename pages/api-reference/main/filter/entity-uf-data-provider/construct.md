---
title: Создать провайдер EntityUFDataProvider::__construct
description: Конструктор EntityUFDataProvider принимает настройки объекта EntitySettings, из которых провайдер берет идентификатор объекта пользовательских полей.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор создает провайдер полей по пользовательским полям объекта. Единственный аргумент — настройки объекта, в которых задан идентификатор объекта пользовательских полей и другие параметры фильтра.

Сигнатура метода в классе `Bitrix\Main\Filter\EntityUFDataProvider`:

```php
function __construct(EntitySettings $settings)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| settings\* | `Bitrix\Main\Filter\EntitySettings` | Задает настройки объекта. Идентификатор объекта пользовательских полей провайдер берет из метода `getUserFieldEntityID` этих настроек |

## Особенности

- Конструктор сохраняет настройки в защищенное свойство и ничего не проверяет.
- Конструктор базового класса не вызывается: свои данные провайдер не инициализирует.
- Список кодов полей, которые исключаются из фильтра, задается не конструктором, а свойством `$ufReserved` в наследнике. Подробнее — [getUfReserved](get-uf-reserved.md).
- Поля строятся при первом вызове [prepareFields](../data-provider/prepare-fields.md) или методов фильтра, которые его вызывают. Конструктор к пользовательским полям не обращается.

## Примеры

**Пример.** Наследник [EntitySettings](../entity-settings/index.md) задает идентификатор объекта пользовательских полей, провайдер возвращает его через метод [getUserFieldEntityID](get-user-field-entity-id.md):

```php
<?php
use Bitrix\Main\Filter\EntitySettings;
use Bitrix\Main\Filter\EntityUFDataProvider;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitEntitySettings extends EntitySettings
{
    public function __construct()
    {
        parent::__construct(['ID' => 'cowork_demo_filter']);
    }

    public function getEntityTypeName()
    {
        return 'COWORK_DEMO';
    }

    public function getUserFieldEntityID()
    {
        return 'COWORK_DEMO';
    }
}

$settings = new DemoUnitEntitySettings();
$provider = new EntityUFDataProvider($settings);

echo get_class($provider->getSettings()), PHP_EOL;
echo $provider->getUserFieldEntityID(), PHP_EOL;
echo implode(', ', $provider->getUfReserved()) ?: 'пусто', PHP_EOL;
```

Код выведет:

```text
DemoUnitEntitySettings
COWORK_DEMO
пусто
```

## Смотрите также

- [EntityUFDataProvider](index.md)
- [EntitySettings](../entity-settings/index.md)
- [EntitySettings::getUserFieldEntityID](../entity-settings/get-user-field-entity-id.md)
