---
title: DataProvider — участники интерфейса настройки прав по коду доступа
description: Класс Bitrix\Main\UI\AccessRights\DataProvider создает участника интерфейса настройки прав — пользователя, группу, отдел или объединение — по типу и идентификатору из кода доступа.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UI\AccessRights`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `DataProvider` нужен, когда интерфейс настройки прав показывает участников роли. Модули хранят участников кодами доступа, например `U1`, `G5` или `DR15`. Класс [AccessCode](../../../access/access-code/index.md) разбирает код на тип и идентификатор, а метод [getEntity](get-entity.md) создает по ним объект участника с интерфейсом [AccessRightEntityInterface](../entity/access-right-entity-interface/index.md). Объект возвращает название, адрес страницы и аватар участника.

Модули `catalog`, `crm`, `tasks`, `mail`, `sender` и класс `Bitrix\UI\AccessRights\V2\AccessRightsBuilder` модуля `ui` получают участников ролей именно так.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getEntity](get-entity.md) | Создает участника по типу и идентификатору из кода доступа | |

## Какие типы поддерживает провайдер {#types}

Провайдер выбирает класс участника по типу в закрытом методе `getEntityClassByType`. Тип — значение константы `TYPE_*` класса [AccessCode](../../../access/access-code/index.md#formats). Классы участников лежат в пространстве имен `Bitrix\Main\UI\AccessRights\Entity`.

| Тип | Константа `AccessCode` | Префиксы кодов доступа | Класс участника |
| --- | --- | --- | --- |
| `users` | `TYPE_USER` | `U`, `IU` | `User` |
| `groups` | `TYPE_GROUP` | `G` | `Group` |
| `sonetgroups` | `TYPE_SOCNETGROUP` | `SG` | `SocnetGroup`, если установлен модуль `socialnetwork` |
| `departments` | `TYPE_DEPARTMENT` | `D`, `DR` | `Department` |
| `structuredepartments` | `TYPE_STRUCTURE_DEPARTMENT` | `SND`, `SNDR` | `StructureDepartment` |
| `structureteams` | `TYPE_STRUCTURE_TEAM` | `SNT`, `SNTR` | `StructureTeam` |
| `access_director` | `TYPE_ACCESS_DIRECTOR` | `AD` | `AccessDirector` |
| `access_deputy` | `TYPE_ACCESS_DEPUTY` | `AT` | `AccessDeputy` |
| `access_employee` | `TYPE_ACCESS_EMPLOYEE` | `AE` | `UserAll` |
| `access_team_director` | `TYPE_ACCESS_TEAM_DIRECTOR` | `ATD` | `AccessTeamDirector` |
| `access_team_deputy` | `TYPE_ACCESS_TEAM_DEPUTY` | `ATT` | `AccessTeamDeputy` |
| `access_team_employee` | `TYPE_ACCESS_TEAM_EMPLOYEE` | `ATE` | `AccessTeamEmployee` |
| `other` | `TYPE_OTHER` | `SU` и коды, которые класс `AccessCode` не распознал | `Other` |

Для типов `chat` и `users_all`, для типа `sonetgroups` без модуля `socialnetwork` и для любой другой строки метод [getEntity](get-entity.md) выбрасывает исключение `Bitrix\Main\UI\AccessRights\Exception\UnknownEntityTypeException`.

Коды `D15` и `DR15` дают один и тот же объект `Department` с идентификатором `15`. Объект не хранит разницу между отделом и отделом с подотделами. Так же совпадают объекты для кодов `SND` и `SNDR`, `SNT` и `SNTR`.

Список типов закрыт. Метод `getEntityClassByType` закрытый (`private`), поэтому наследник класса не может добавить в список свой тип. Своего участника создавайте конструктором своего класса — подробнее в разделе [Как реализовать интерфейс](../entity/access-right-entity-interface/index.md#extend).

**Пример.** Код разбирает коды доступа и выводит, какой класс участника создает провайдер. Для кода `CHAT5` провайдер выбрасывает исключение:

```php
<?php
use Bitrix\Main\Access\AccessCode;
use Bitrix\Main\UI\AccessRights\DataProvider;
use Bitrix\Main\UI\AccessRights\Exception\UnknownEntityTypeException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$provider = new DataProvider();

foreach (['G1', 'AD', 'AE', 'SU5', 'X1', 'CHAT5'] as $code)
{
    $accessCode = new AccessCode($code);

    try
    {
        $entity = $provider->getEntity($accessCode->getEntityType(), $accessCode->getEntityId());
        $result = (new ReflectionClass($entity))->getShortName();
    }
    catch (UnknownEntityTypeException $exception)
    {
        $result = 'тип не поддерживается';
    }

    echo $code . ' (' . $accessCode->getEntityType() . '): ' . $result . PHP_EOL;
}
```

Код выведет:

```text
G1 (groups): Group
AD (access_director): AccessDirector
AE (access_employee): UserAll
SU5 (other): Other
X1 (other): Other
CHAT5 (chat): тип не поддерживается
```

## Смотрите также

- [AccessRightEntityInterface](../entity/access-right-entity-interface/index.md)
- [AccessCode](../../../access/access-code/index.md)
