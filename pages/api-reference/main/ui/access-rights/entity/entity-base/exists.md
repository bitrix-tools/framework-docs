---
title: Проверить, есть ли участник EntityBase::exists
description: Метод EntityBase::exists проверяет, загрузил ли метод loadModel данные участника интерфейса настройки прав.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityBase::exists` проверяет, загрузил ли метод `loadModel` данные участника. Вызывайте метод `exists`, чтобы не показывать в роли участника, которого удалили. Например, класс `Bitrix\UI\AccessRights\V2\AccessRightsBuilder` модуля `ui` не добавляет в роль участника, для которого метод вернул `false`.

Сигнатура метода в классе `Bitrix\Main\UI\AccessRights\Entity\EntityBase`:

```php
public function exists(): bool
```

## Возвращаемое значение

Метод приводит свойство `$model` к логическому типу. Он возвращает `true`, если в свойстве есть данные, и `false`, если свойство пустое.

Когда метод возвращает `true` у классов ядра — на странице [AccessRightEntityInterface::exists](../access-right-entity-interface/exists.md).

## Особенности

- Метод не обращается к базе данных. Он проверяет данные, которые объект загрузил при создании.
- Пустой массив, пустая строка и `null` в свойстве `$model` означают, что участника нет. PHP приводит к `true` любой объект, даже пустую коллекцию. Если метод `loadModel` получает коллекцию, проверьте ее размер и не записывайте пустую коллекцию в `$model`.
- Если участник есть и без загруженных данных, переопределите метод в наследнике. Например, у класса `Other` метод всегда возвращает `true`, а у класса `UserAll` — для идентификатора `0`.

## Примеры

**Пример.** Код проверяет две команды. Команды с идентификатором `8` в списке нет, поэтому метод `loadModel` оставляет свойство `$model` пустым:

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
    echo $id . ': ' . var_export((new DemoApiTeamEntity($id))->exists(), true) . PHP_EOL;
}
```

Код выведет:

```text
7: true
8: false
```

## Смотрите также

- [EntityBase::__construct](construct.md)
- [Что реализует наследник](index.md#extend)
