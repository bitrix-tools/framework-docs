---
title: Получить идентификатор объекта пользовательских полей EntityUFDataProvider::getUserFieldEntityID
description: Метод getUserFieldEntityID возвращает идентификатор объекта пользовательских полей из настроек провайдера — по нему читается описание полей.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает идентификатор объекта пользовательских полей. По этому идентификатору провайдер читает описание полей объекта, например `CRM_DEAL` или `USER`.

Сигнатура метода в классе `Bitrix\Main\Filter\EntityUFDataProvider`:

```php
public function getUserFieldEntityID()
```

Метод не принимает аргументов.

## Возвращаемое значение

Строка — идентификатор объекта пользовательских полей. Метод возвращает значение метода `getUserFieldEntityID` настроек, переданных в конструктор.

Если настройки возвращают пустую строку, поля фильтра будут пустыми: провайдер не читает описание полей и возвращает пустой список.

## Особенности

- Метод не обращается к базе данных, а только переадресует вызов настройкам.
- Идентификатор участвует в кешировании описания полей: список читается один раз на хит для каждого идентификатора.

## Примеры

**Пример.** Настройки задают идентификатор объекта `COWORK_DEMO`, провайдер возвращает его:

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

$provider = new EntityUFDataProvider(new DemoUnitEntitySettings());

echo $provider->getUserFieldEntityID(), PHP_EOL;
```

Код выведет:

```text
COWORK_DEMO
```

## Смотрите также

- [EntityUFDataProvider](index.md)
- [EntitySettings::getUserFieldEntityID](../entity-settings/get-user-field-entity-id.md)
- [prepareFields](../data-provider/prepare-fields.md)
