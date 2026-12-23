---
title: EntityBase — основа участника в интерфейсе настройки прав
description: 'Абстрактный класс Bitrix\Main\UI\AccessRights\Entity\EntityBase — основа объектов, которым выдают права в интерфейсе настройки прав. Класс хранит идентификатор, собирает данные участника в массив и проверяет, есть ли участник.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UI\AccessRights\Entity`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `EntityBase` — основа участника роли в интерфейсе настройки прав. Участник — это пользователь, группа, отдел или другое объединение, которому выдают права. Класс частично реализует интерфейс [AccessRightEntityInterface](../access-right-entity-interface/index.md). Он хранит идентификатор, собирает данные участника в массив и проверяет, есть ли участник. Остальное определяет наследник.

Наследуйте класс, если в роли нужно показать участника, для которого в ядре нет готового класса, например команду из таблицы своего модуля.

Чтобы получить участника по коду доступа `U1`, `G5` или `DR15`, вызовите метод [DataProvider::getEntity](../../data-provider/get-entity.md). Он создает объект готового класса, поэтому свой класс не нужен.

Объект только описывает участника для интерфейса. Он не проверяет и не выдает права.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Запоминает идентификатор и загружает данные участника | |
| [getMetaData](get-meta-data.md) | Возвращает тип, идентификатор, название, адрес и аватар одним массивом | |
| [getId](get-id.md) | Возвращает идентификатор участника | |
| [getType](get-type.md) | Возвращает тип участника. Абстрактный метод | |
| [getName](get-name.md) | Возвращает название участника. Абстрактный метод | |
| [getUrl](get-url.md) | Возвращает адрес страницы участника. Абстрактный метод | |
| [getAvatar](get-avatar.md) | Возвращает адрес аватара участника. Абстрактный метод | |
| [exists](exists.md) | Проверяет, есть ли участник с таким идентификатором | |

## Что реализует наследник {#extend}

Наследник обязан реализовать пять абстрактных методов.

| Метод | Кто вызывает | Что делает наследник |
| --- | --- | --- |
| `loadModel()` | Конструктор | Загружает данные участника по `$this->id` и записывает их в `$this->model`. Если участника нет, оставляет свойство пустым |
| [getType](get-type.md) | `getMetaData` и код модуля | Возвращает тип участника — константу `TYPE_*` класса [AccessCode](../../../../access/access-code/index.md#formats) |
| [getName](get-name.md) | `getMetaData` и код модуля | Возвращает название, а если участника нет — пустую строку |
| [getUrl](get-url.md) | `getMetaData` и код модуля | Возвращает адрес страницы, а если ее нет — пустую строку |
| [getAvatar](get-avatar.md) | `getMetaData` и код модуля | Возвращает адрес картинки, а если ее нет — `null` или пустую строку |

Метод `loadModel` защищенный (`protected`). Код приложения не вызывает его напрямую — это делает конструктор.

Методы [getId](get-id.md), [getMetaData](get-meta-data.md) и [exists](exists.md) уже реализованы. Переопределите метод `exists`, если участник есть и без данных в `$model`. Например, так делают классы `Other` и `UserAll`.

Наследнику доступны два защищенных свойства:

- `$id` — идентификатор, который передали в конструктор,
- `$model` — данные участника. Базовый класс не задает их тип, поэтому подходит массив или объект ORM.

Метод [DataProvider::getEntity](../../data-provider/get-entity.md) создает только классы ядра из своего списка. Объект своего класса создавайте конструктором.

## Наследники в ядре {#implementations}

Все классы участников модуля `main` наследуют класс `EntityBase`. Это `User`, `Group`, `SocnetGroup`, `Department`, `StructureDepartment`, `StructureTeam`, объединения вроде `UserAll` и класс `Other`. Что возвращает каждый класс — в разделе [Реализации в ядре](../access-right-entity-interface/index.md#implementations).

## Примеры

**Пример.** Класс `DemoApiTeamEntity` описывает команду и берет ее название из массива. Код создает двух участников. Если участник есть, код выводит его данные. Команды с идентификатором `8` в массиве нет:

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
    $team = new DemoApiTeamEntity($id);

    if (!$team->exists())
    {
        echo $id . ': участника нет' . PHP_EOL;
        continue;
    }

    echo $id . ': ' . json_encode(
        $team->getMetaData(),
        JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES
    ) . PHP_EOL;
}
```

Код выведет:

```text
7: {"type":"other","id":7,"name":"Команда поддержки","url":"/teams/7/","avatar":null}
8: участника нет
```

## Смотрите также

- [AccessRightEntityInterface](../access-right-entity-interface/index.md)
- [DataProvider](../../data-provider/index.md)
- [AccessCode](../../../../access/access-code/index.md)
