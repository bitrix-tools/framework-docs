---
title: Получить адрес аватара участника EntityBase::getAvatar
description: Абстрактный метод EntityBase::getAvatar возвращает адрес аватара участника интерфейса настройки прав. Размер по умолчанию — 58 × 58 пикселей.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityBase::getAvatar` возвращает адрес картинки, которую интерфейс настройки прав показывает рядом с названием участника. Метод абстрактный — наследник обязан его реализовать. Чтобы собрать данные участника, метод [getMetaData](get-meta-data.md) вызывает `getAvatar` без аргументов и записывает результат в ключ `avatar`.

Сигнатура метода в классе `Bitrix\Main\UI\AccessRights\Entity\EntityBase`:

```php
abstract public function getAvatar(int $width = 58, int $height = 58): ?string
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| width | `int` | Задает ширину аватара в пикселях. По умолчанию — `58` |
| height | `int` | Задает высоту аватара в пикселях. По умолчанию — `58` |

## Возвращаемое значение

Метод возвращает строку с адресом картинки. Если аватара нет, верните `null` или пустую строку.

Какие аватары возвращают классы ядра — на странице [AccessRightEntityInterface::getAvatar](../access-right-entity-interface/get-avatar.md).

## Особенности

- Оставьте у обоих параметров значения по умолчанию. Если наследник сделает параметры обязательными, PHP остановит выполнение с ошибкой совместимости.
- Базовый класс не меняет размер картинки. Наследник сам учитывает `width` и `height`. Если картинка хранится в таблице файлов, получите уменьшенную копию методом `CFile::ResizeImageGet`. Например, так делает класс `User`.

## Примеры

**Пример.** Класс `DemoApiTeamEntity` выбирает одну из двух картинок по ширине. Метод `getMetaData` возвращает адрес картинки размера по умолчанию:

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
        if (!$this->model)
        {
            return null;
        }

        return $width > 58 ? '/images/team-large.png' : '/images/team-small.png';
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

echo $team->getAvatar(100, 100) . PHP_EOL;
echo $team->getMetaData()['avatar'] . PHP_EOL;
var_export((new DemoApiTeamEntity(8))->getAvatar());
```

Код выведет:

```text
/images/team-large.png
/images/team-small.png
NULL
```

## Смотрите также

- [EntityBase::getMetaData](get-meta-data.md)
- [EntityBase::getName](get-name.md)
