---
title: AccessRightEntityInterface — участник в интерфейсе настройки прав
description: Интерфейс Bitrix\Main\UI\AccessRights\Entity\AccessRightEntityInterface описывает объект, которому выдают права в интерфейсе настройки прав, — пользователя, группу, отдел или другое объединение. Объект возвращает тип, идентификатор, название, адрес и аватар.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UI\AccessRights\Entity`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `AccessRightEntityInterface` описывает участника роли в интерфейсе настройки прав — пользователя, группу пользователей, отдел, группу соцсети или объединение вроде «Всем сотрудникам». Интерфейс настройки прав показывает роли вместе с участниками, а у каждого участника — название и аватар. Методы интерфейса возвращают данные участника для этого списка.

Модули хранят участников кодами доступа, например `U1`, `G5` или `DR15`. Класс [AccessCode](../../../../access/access-code/index.md) разбирает код на тип и идентификатор, а метод [DataProvider::getEntity](../../data-provider/get-entity.md) создает по ним объект с этим интерфейсом. Например, так получают участников ролей модули `catalog`, `crm`, `tasks` и класс `Bitrix\UI\AccessRights\V2\AccessRightsBuilder` модуля `ui`.

Объект только описывает участника для интерфейса. Права он не проверяет и не выдает.

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект по идентификатору и загружает данные участника | |
| [getMetaData](get-meta-data.md) | Возвращает тип, идентификатор, название, адрес и аватар одним массивом | |
| [getId](get-id.md) | Возвращает идентификатор участника | |
| [getType](get-type.md) | Возвращает тип участника для интерфейса настройки прав | |
| [getUrl](get-url.md) | Возвращает адрес страницы участника | |
| [getName](get-name.md) | Возвращает название участника | |
| [getAvatar](get-avatar.md) | Возвращает адрес аватара участника | |
| [exists](exists.md) | Проверяет, есть ли участник с таким идентификатором | |

## Реализации в ядре {#implementations}

Все реализации модуля `main` лежат в пространстве имен `Bitrix\Main\UI\AccessRights\Entity` и наследуют абстрактный класс [EntityBase](../entity-base/index.md). Своих страниц в справочнике у реализаций нет. Метод [DataProvider::getEntity](../../data-provider/get-entity.md) выбирает класс по типу из кода доступа — подробнее в разделе [Какие типы поддерживает провайдер](../../data-provider/index.md#types).

| Класс | Что описывает | Результат `getType` |
| --- | --- | --- |
| `User` | Пользователь | `users` |
| `Group` | Группа пользователей | `groups` |
| `SocnetGroup` | Группа модуля Социальная сеть | `sonetgroups` |
| `Department` | Отдел из структуры модуля `intranet` | `departments` |
| `StructureDepartment` | Отдел из структуры модуля `humanresources` | `structuredepartments` |
| `StructureTeam` | Команда из структуры модуля `humanresources` | `structureteams` |
| `AccessDirector` | Объединение «Руководителям» | `groups` |
| `AccessDeputy` | Объединение «Заместителям», наследует `AccessDirector` | `groups` |
| `UserAll` | Объединение «Всем сотрудникам» | `users` |
| `AccessTeamDirector` | Объединение «Руководителям команд» | `groups` |
| `AccessTeamDeputy` | Объединение «Заместителям руководителей команд», наследует `AccessTeamDirector` | `groups` |
| `AccessTeamEmployee` | Объединение «Участникам команд», наследует `AccessTeamDirector` | `groups` |
| `Other` | Участник без данных: название, адрес и аватар — пустые строки | `other` |

Метод `getName` берет названия объединений из языкового файла модуля `main`. В таблице — названия из русской локализации.

Класс `User` объявляет и свой статический метод `preLoadModels`. Он загружает данные нескольких пользователей одним запросом по фильтру для [UserTable](../../../../user-table/index.md), например `['=ID' => [1, 5, 7]]`. Объекты `User`, которые код создает после этого, берут уже загруженные данные и не обращаются к базе данных. Вызывайте метод перед тем, как получить данные многих пользователей.

## Как реализовать интерфейс {#extend}

Свой класс наследуйте от абстрактного класса `EntityBase`. Класс `EntityBase` реализует часть методов интерфейса:

- конструктор запоминает идентификатор в свойстве `$id` и вызывает метод `loadModel`,
- метод `getId` возвращает идентификатор из конструктора,
- метод `getMetaData` собирает массив из результатов `getType`, `getId`, `getName`, `getUrl` и `getAvatar`,
- метод `exists` возвращает `true`, если в свойстве `$model` есть данные.

Наследник реализует методы `getType`, `getName`, `getUrl`, `getAvatar` и защищенный метод `loadModel`. Метод `loadModel` загружает данные участника и записывает их в свойство `$model`. Если участника нет, свойство остается пустым. В методе `getAvatar` задайте значения параметров по умолчанию, например `58`. Метод `getMetaData` вызывает `getAvatar` без аргументов.

Метод [DataProvider::getEntity](../../data-provider/get-entity.md) создает только классы ядра из своего списка. Свой класс создавайте конструктором.

**Пример.** Код объявляет класс участника, который берет название из массива, и выводит данные двух участников. Участника с идентификатором `8` в массиве нет:

```php
<?php
use Bitrix\Main\Access\AccessCode;
use Bitrix\Main\UI\AccessRights\Entity\EntityBase;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoApiTeamEntity extends EntityBase
{
    private const TEAMS = [
        7 => 'Команда поддержки',
    ];

    public function getType(): string
    {
        return AccessCode::TYPE_OTHER;
    }

    public function getName(): string
    {
        return $this->model['NAME'] ?? '';
    }

    public function getUrl(): string
    {
        return $this->model ? '/teams/' . $this->getId() . '/' : '';
    }

    public function getAvatar(int $width = 58, int $height = 58): ?string
    {
        return null;
    }

    protected function loadModel()
    {
        if (isset(self::TEAMS[$this->id]))
        {
            $this->model = ['NAME' => self::TEAMS[$this->id]];
        }
    }
}

foreach ([7, 8] as $id)
{
    $entity = new DemoApiTeamEntity($id);

    echo json_encode($entity->getMetaData(), JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES)
        . ' exists: ' . var_export($entity->exists(), true) . PHP_EOL;
}
```

Код выведет:

```text
{"type":"other","id":7,"name":"Команда поддержки","url":"/teams/7/","avatar":null} exists: true
{"type":"other","id":8,"name":"","url":"","avatar":null} exists: false
```

## Смотрите также

- [DataProvider](../../data-provider/index.md)
- [AccessCode](../../../../access/access-code/index.md)
- [UserModel](../../../../access/user/user-model/index.md)
