---
title: EntitySettings — настройки провайдера фильтра для типа объекта
description: Абстрактный класс Bitrix\Main\Filter\EntitySettings расширяет настройки фильтра набором флагов и методами типа объекта и идентификатора пользовательских полей.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Filter`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `EntitySettings` — базовый для настроек провайдера данных фильтра, когда фильтр описывает объекты одного типа. Он расширяет [Settings](../settings/index.md) набором флагов и двумя абстрактными методами. Методы возвращают тип объекта и идентификатор его пользовательских полей.

Наследника создают вместе со своим провайдером данных, когда настройки фильтра зависят от типа объекта или от включенных возможностей. Готовый наследник в модуле `main` — `UserSettings`, он описывает настройки фильтра пользователей. Как связаны фильтр и провайдер, описано на странице [Filter](../filter/index.md).

## Конструктор

Класс абстрактный, поэтому объект создают через наследника. Конструктор принимает массив параметров, передает его в конструктор [Settings](../settings/index.md) и читает ключ `flags`.

- `ID` — идентификатор настроек. Обязательный ключ, конструктор [Settings](../settings/index.md) выбрасывает `Bitrix\Main\ArgumentException`, если ключа нет или значение пустое.
- `flags` — набор флагов в виде целого числа. Необязательный ключ, по умолчанию `FLAG_NONE`. Конструктор приводит значение к `int`.

Значения флагов задают наследники. В модуле `main` объявлена только константа `FLAG_NONE` со значением `0`. Модули объявляют свои константы в конкретных наследниках, например в модуле `crm` класс `DealSettings` задает флаги со значениями `1` и `2`.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getEntityTypeName](get-entity-type-name.md) | Возвращает тип объекта в настройках фильтра | |
| [getUserFieldEntityID](get-user-field-entity-id.md) | Возвращает идентификатор объекта пользовательских полей | |
| [checkFlag](check-flag.md) | Проверяет, что в наборе включены все биты флага | |

## Наследники

Абстрактный класс наследуют настройки фильтров конкретных объектов:

- `UserSettings` в модуле `main` описывает настройки фильтра пользователей.
- `EntitySettings` в модуле `crm` — базовый для настроек фильтров объектов CRM, от него наследуют настройки сделок, контактов и компаний.
- `WorkgroupSettings` и `UserToGroupSettings` в модуле `socialnetwork` описывают настройки фильтра рабочих групп и связей пользователя с группой.
- [Settings](../settings/index.md) в модуле `rpa` и `SpecificDocumentSettings` в модуле `catalog` описывают настройки фильтров элементов процессов и складских документов.

## Примеры

**Пример.** Наследник объявляет два флага и реализует абстрактные методы. Код создает настройки с обоими флагами и выводит тип объекта, идентификатор пользовательских полей и результат проверки флагов:

```php
<?php
use Bitrix\Main\Filter\EntitySettings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class CoworkDemoSettings extends EntitySettings
{
    const FLAG_COLOR = 1;
    const FLAG_SIZE = 2;

    public function getEntityTypeName()
    {
        return 'COWORK_DEMO';
    }

    public function getUserFieldEntityID()
    {
        return 'COWORK_DEMO';
    }
}

$settings = new CoworkDemoSettings([
    'ID' => 'cowork_demo',
    'flags' => CoworkDemoSettings::FLAG_COLOR | CoworkDemoSettings::FLAG_SIZE,
]);

echo $settings->getEntityTypeName(), ' ', $settings->getUserFieldEntityID(), PHP_EOL;
var_export([
    'zero' => $settings->checkFlag(0),
    'color' => $settings->checkFlag(CoworkDemoSettings::FLAG_COLOR),
    'all' => $settings->checkFlag(CoworkDemoSettings::FLAG_COLOR | CoworkDemoSettings::FLAG_SIZE),
    'missing' => $settings->checkFlag(CoworkDemoSettings::FLAG_COLOR | 4),
]);
```

Код выведет:

```text
COWORK_DEMO COWORK_DEMO
array (
  'zero' => true,
  'color' => true,
  'all' => true,
  'missing' => false,
)
```

**Пример.** Готовый наследник `UserSettings` из модуля `main` описывает настройки фильтра пользователей. Код создает настройки с ключами `ID` и `WHITE_LIST` и выводит тип объекта, идентификатор пользовательских полей и идентификатор настроек:

```php
<?php
use Bitrix\Main\Filter\UserSettings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$settings = new UserSettings([
    'ID' => 'cowork_user_filter',
    'WHITE_LIST' => [1, 2],
]);

echo $settings->getEntityTypeName(), PHP_EOL;
echo $settings->getUserFieldEntityID(), PHP_EOL;
echo $settings->getID(), PHP_EOL;
```

Код выведет:

```text
USER
USER
cowork_user_filter
```

## Смотрите также

- [Settings](../settings/index.md)
- [Filter](../filter/index.md)
- [getEntityTypeName](get-entity-type-name.md)
- [getUserFieldEntityID](get-user-field-entity-id.md)
- [checkFlag](check-flag.md)
