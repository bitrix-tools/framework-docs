---
title: Получить тип объекта EntitySettings::getEntityTypeName
description: Абстрактный метод EntitySettings::getEntityTypeName возвращает тип объекта, к которому относится фильтр. Наследник реализует метод сам.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntitySettings::getEntityTypeName` возвращает тип объекта, к которому относятся настройки фильтра. Метод абстрактный, своего значения у него нет, наследник обязан его реализовать.

Фабрика фильтров модуля `crm` вызывает метод, когда нужно назвать неподдерживаемый объект в исключении. Поэтому значение должно быть понятным кодом типа.

Сигнатура метода в классе `Bitrix\Main\Filter\EntitySettings`:

```php
abstract public function getEntityTypeName();
```

## Возвращаемое значение

Докблок метода объявляет возврат строки `string`. У наследников модулей `main` и `socialnetwork` это строка с кодом типа.

Наследники модуля `crm` возвращают числовой идентификатор типа. Абстрактный `EntitySettings` модуля `crm` отдает результат `getEntityTypeID()`, в базовом классе — константу `\CCrmOwnerType::Undefined`. Фабрика `crm` подставляет это значение в текст исключения о неподдерживаемом объекте.

Конкретное значение задает наследник, в базовом классе значения нет.

## Реализации

Готовые наследники возвращают такие значения:

| Класс | Модуль | Что возвращает |
| --- | --- | --- |
| `UserSettings` | `main` | `'USER'` |
| `WorkgroupSettings` | `socialnetwork` | `'WORKGROUP'` |
| `UserToGroupSettings` | `socialnetwork` | `'USER_TO_WORKGROUP'` |
| `EntitySettings` (абстрактный) | `crm` | Результат метода `getEntityTypeID()`, в базовом классе — константа `Undefined` класса `CCrmOwnerType` |

## Особенности

Метод объявлен абстрактным, поэтому промежуточный наследник тоже остается абстрактным, пока не реализует его. Абстрактный класс `EntitySettings` модуля `crm` реализует метод через `getEntityTypeID()` и оставляет значение на усмотрение конкретного объекта.

## Примеры

**Пример.** Наследник возвращает тип объекта, код создает настройки и выводит значение метода:

```php
<?php
use Bitrix\Main\Filter\EntitySettings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class CoworkEntitySettings extends EntitySettings
{
    public function getEntityTypeName()
    {
        return 'COWORK_ENTITY';
    }

    public function getUserFieldEntityID()
    {
        return 'COWORK_ENTITY';
    }
}

$settings = new CoworkEntitySettings(['ID' => 'cowork_demo']);

echo $settings->getEntityTypeName();
```

Код выведет `COWORK_ENTITY`.

## Смотрите также

- [EntitySettings](index.md)
- [getUserFieldEntityID](get-user-field-entity-id.md)
