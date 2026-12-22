---
title: Получить тип участника AccessRightEntityInterface::getType
description: Метод AccessRightEntityInterface::getType возвращает тип участника интерфейса настройки прав — значение одной из констант TYPE_* класса AccessCode, например users или groups.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessRightEntityInterface::getType` возвращает тип участника для интерфейса настройки прав. Тип — значение одной из констант `TYPE_*` класса [AccessCode](../../../../access/access-code/index.md#formats), например `users` или `groups`.

Сигнатура метода в интерфейсе `Bitrix\Main\UI\AccessRights\Entity\AccessRightEntityInterface`:

```php
public function getType(): string;
```

## Возвращаемое значение

Метод возвращает строку с типом участника. Значения по реализациям ядра:

| Класс | Тип | Константа `AccessCode` |
| --- | --- | --- |
| `User`, `UserAll` | `users` | `TYPE_USER` |
| `Group`, `AccessDirector`, `AccessDeputy`, `AccessTeamDirector`, `AccessTeamDeputy`, `AccessTeamEmployee` | `groups` | `TYPE_GROUP` |
| `SocnetGroup` | `sonetgroups` | `TYPE_SOCNETGROUP` |
| `Department` | `departments` | `TYPE_DEPARTMENT` |
| `StructureDepartment` | `structuredepartments` | `TYPE_STRUCTURE_DEPARTMENT` |
| `StructureTeam` | `structureteams` | `TYPE_STRUCTURE_TEAM` |
| `Other` | `other` | `TYPE_OTHER` |

## Особенности

Тип участника не всегда совпадает с типом, по которому метод [DataProvider::getEntity](../../data-provider/get-entity.md) создал объект. Провайдер создает объединение «Всем сотрудникам» по типу `access_employee`, а метод `getType` у него возвращает `users`. Провайдер создает объединения руководителей, заместителей и участников команд тоже по их собственным типам, например `access_director`, а метод `getType` у них возвращает `groups`.

Не восстанавливайте код доступа по результату `getType`. Храните исходный код доступа, например `AE` или `AD15`, рядом с объектом участника.

## Примеры

**Пример.** Код получает участников по кодам доступа и выводит тип кода и тип участника:

```php
<?php
use Bitrix\Main\Access\AccessCode;
use Bitrix\Main\UI\AccessRights\DataProvider;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$provider = new DataProvider();

foreach (['G1', 'AD', 'AE', 'ATE', 'SU5'] as $code)
{
    $accessCode = new AccessCode($code);
    $entity = $provider->getEntity($accessCode->getEntityType(), $accessCode->getEntityId());

    echo $code . ': ' . $accessCode->getEntityType() . ' → ' . $entity->getType() . PHP_EOL;
}
```

Код выведет:

```text
G1: groups → groups
AD: access_director → groups
AE: access_employee → users
ATE: access_team_employee → groups
SU5: other → other
```

## Смотрите также

- [AccessCode](../../../../access/access-code/index.md)
- [DataProvider::getEntity](../../data-provider/get-entity.md)
