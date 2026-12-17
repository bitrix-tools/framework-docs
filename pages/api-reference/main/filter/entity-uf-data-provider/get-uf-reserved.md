---
title: Получить исключенные поля EntityUFDataProvider::getUfReserved
description: Метод getUfReserved возвращает коды пользовательских полей, которые провайдер исключает из фильтра, даже если они подходят по настройкам показа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает коды пользовательских полей, которые нужно исключить из фильтра. Список задает наследник в защищенном свойстве `$ufReserved`: в самом классе `EntityUFDataProvider` свойство объявлено пустым массивом.

Сигнатура метода в классе `Bitrix\Main\Filter\EntityUFDataProvider`:

```php
public function getUfReserved()
```

Метод не принимает аргументов.

## Возвращаемое значение

Массив кодов полей, например `['UF_DEPARTMENT', 'UF_PUBLIC']`. Пустой массив означает, что провайдер ничего не исключает.

Список применяет защищенный метод `postFilterFields`: он удаляет из описания полей записи с этими кодами. Исключение действует до проверки показа в фильтре, поэтому исключенного поля нет в списке даже при включенном показе.

## Особенности

- Исключение работает по коду поля, а не по названию. Коды, которых нет у объекта, игнорируются.
- Наследник в ядре — `Bitrix\Main\Filter\UserUFDataProvider`: он исключает служебные поля пользователя, например `UF_DEPARTMENT` и `UF_TIMEMAN`.
- Список кодов неизменяемый: метода, который добавляет код после создания провайдера, нет.

## Примеры

**Пример.** Наследник исключает поле `UF_COWORK_TAG`. Пример создает два временных поля, выводит состав фильтра и удаляет поля:

```php
<?php
use Bitrix\Main\Filter\EntitySettings;
use Bitrix\Main\Filter\EntityUFDataProvider;
use Bitrix\Main\Filter\Filter;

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

final class DemoUnitReservedProvider extends EntityUFDataProvider
{
    protected $ufReserved = ['UF_COWORK_TAG'];
}

$entity = new CUserTypeEntity();
$fieldIds = [];
foreach (['UF_COWORK_WEIGHT' => 'integer', 'UF_COWORK_TAG' => 'string'] as $name => $type)
{
    $fieldIds[] = $entity->Add([
        'ENTITY_ID' => 'COWORK_DEMO',
        'FIELD_NAME' => $name,
        'USER_TYPE_ID' => $type,
        'MANDATORY' => 'N',
        'SHOW_FILTER' => 'S',
        'EDIT_FORM_LABEL' => ['ru' => $name, 'en' => $name],
    ]);
}

try
{
    $provider = new DemoUnitReservedProvider(new DemoUnitEntitySettings());
    $filter = new Filter('cowork_demo_filter', $provider);

    echo 'исключено: ', implode(', ', $provider->getUfReserved()), PHP_EOL;
    echo 'в фильтре: ', implode(', ', array_keys($filter->getFields())), PHP_EOL;
}
finally
{
    foreach ($fieldIds as $fieldId)
    {
        if ($fieldId)
        {
            $entity->Delete($fieldId);
        }
    }
}
```

Код выведет:

```text
исключено: UF_COWORK_TAG
в фильтре: UF_COWORK_WEIGHT
```

## Смотрите также

- [EntityUFDataProvider](index.md)
- [prepareFields](../data-provider/prepare-fields.md)
- [EntitySettings](../entity-settings/index.md)
