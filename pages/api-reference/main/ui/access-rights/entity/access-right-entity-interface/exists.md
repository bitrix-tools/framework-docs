---
title: Проверить, есть ли участник AccessRightEntityInterface::exists
description: Метод AccessRightEntityInterface::exists проверяет, есть ли участник интерфейса настройки прав с таким идентификатором — пользователь, группа, отдел или узел структуры.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessRightEntityInterface::exists` проверяет, нашлись ли данные участника, когда код создал объект. Результат метода нужен, чтобы не показывать в интерфейсе настройки прав участника, которого удалили. Например, класс `Bitrix\UI\AccessRights\V2\AccessRightsBuilder` модуля `ui` не добавляет в роль участника, для которого метод вернул `false`.

Сигнатура метода в интерфейсе `Bitrix\Main\UI\AccessRights\Entity\AccessRightEntityInterface`:

```php
public function exists(): bool;
```

## Возвращаемое значение

Метод возвращает `true`, если участник есть, и `false`, если нет.

| Класс | Когда метод возвращает `true` |
| --- | --- |
| `User`, `Group`, `SocnetGroup` | Пользователь или группа с таким идентификатором есть в базе данных |
| `Department` | Отдел с таким идентификатором есть в структуре модуля `intranet` |
| `StructureDepartment`, `StructureTeam` | Узел с таким идентификатором есть в структуре модуля `humanresources`. Без этого модуля метод возвращает `false` |
| `AccessDirector`, `AccessDeputy`, `UserAll`, `AccessTeamDirector`, `AccessTeamDeputy`, `AccessTeamEmployee` | Идентификатор равен `0` или в структуре модуля `humanresources` есть узел с таким идентификатором |
| `Other` | Всегда |

Метод класса [EntityBase](../entity-base/index.md) возвращает `true`, если метод `loadModel` записал данные в свойство `$model`.

## Особенности

Метод не обращается к базе данных. Он проверяет данные, которые объект загрузил при создании. Классы `User`, `Group` и `SocnetGroup` хранят загруженные данные до конца выполнения скрипта. Если участника удалили после того, как в том же скрипте создали объект с его идентификатором, у нового объекта метод все равно возвращает `true`.

## Примеры

**Пример.** Код проверяет участников по кодам доступа. Группы и узла структуры с идентификатором `999999999` на сайте нет:

```php
<?php
use Bitrix\Main\Access\AccessCode;
use Bitrix\Main\UI\AccessRights\DataProvider;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$provider = new DataProvider();

foreach (['G1', 'G999999999', 'AD', 'AD999999999', 'SU5'] as $code)
{
    $accessCode = new AccessCode($code);
    $entity = $provider->getEntity($accessCode->getEntityType(), $accessCode->getEntityId());

    echo $code . ': ' . var_export($entity->exists(), true) . PHP_EOL;
}
```

Код выведет:

```text
G1: true
G999999999: false
AD: true
AD999999999: false
SU5: true
```

Класс `AccessCode` относит код `SU5` к типу `other`, и для такого кода провайдер создает объект `Other`. Метод `exists` у такого объекта всегда возвращает `true`.

## Смотрите также

- [AccessRightEntityInterface::__construct](construct.md)
- [AccessRightEntityInterface::getName](get-name.md)
