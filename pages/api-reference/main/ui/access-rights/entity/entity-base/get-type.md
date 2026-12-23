---
title: Получить тип участника EntityBase::getType
description: Абстрактный метод EntityBase::getType возвращает тип участника интерфейса настройки прав. Наследник возвращает одну из констант TYPE_* класса AccessCode.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityBase::getType` возвращает тип участника. Метод абстрактный — наследник обязан его реализовать. Чтобы собрать данные участника, метод [getMetaData](get-meta-data.md) вызывает `getType` и записывает результат в ключ `type`.

Сигнатура метода в классе `Bitrix\Main\UI\AccessRights\Entity\EntityBase`:

```php
abstract public function getType(): string
```

## Возвращаемое значение

Метод возвращает строку — значение константы `TYPE_*` класса [AccessCode](../../../../access/access-code/index.md#formats). Частые значения для своего класса:

| Константа | Значение | Когда использовать |
| --- | --- | --- |
| `AccessCode::TYPE_USER` | `users` | Участник — пользователь |
| `AccessCode::TYPE_GROUP` | `groups` | Участник — группа или объединение пользователей |
| `AccessCode::TYPE_OTHER` | `other` | Для участника нет подходящего типа |

Какие типы возвращают классы ядра — на странице [AccessRightEntityInterface::getType](../access-right-entity-interface/get-type.md).

## Особенности

- Базовый класс не проверяет значение. Если наследник возвращает строку, которой нет среди констант `TYPE_*`, метод `getMetaData` записывает ее в массив без изменений.
- Метод не участвует в выборе класса. Метод [DataProvider::getEntity](../../data-provider/get-entity.md) выбирает класс по типу из кода доступа и не вызывает `getType`.

## Примеры

**Пример.** Класс `DemoApiTeamEntity` описывает команду пользователей и возвращает тип группы:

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
        return AccessCode::TYPE_GROUP;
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

$team = new DemoApiTeamEntity(7);

echo $team->getType() . PHP_EOL;
echo $team->getMetaData()['type'] . PHP_EOL;
```

Код выведет:

```text
groups
groups
```

## Смотрите также

- [AccessCode](../../../../access/access-code/index.md)
- [EntityBase::getMetaData](get-meta-data.md)
