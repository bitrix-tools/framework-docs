---
title: Получить адрес страницы участника EntityBase::getUrl
description: Абстрактный метод EntityBase::getUrl возвращает адрес страницы участника интерфейса настройки прав. Если страницы нет, наследник возвращает пустую строку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityBase::getUrl` возвращает адрес страницы участника, например страницы команды. Метод абстрактный — наследник обязан его реализовать. Чтобы собрать данные участника, метод [getMetaData](get-meta-data.md) вызывает `getUrl` и записывает результат в ключ `url`.

Сигнатура метода в классе `Bitrix\Main\UI\AccessRights\Entity\EntityBase`:

```php
abstract public function getUrl(): string
```

## Возвращаемое значение

Метод возвращает строку с адресом. Классы ядра возвращают адрес без домена, например `/company/personal/user/5/`. Если у участника нет страницы, верните пустую строку. Метод не может вернуть `null` — сигнатура объявляет тип возврата `string`.

Какие адреса возвращают классы ядра — на странице [AccessRightEntityInterface::getUrl](../access-right-entity-interface/get-url.md).

## Особенности

Перед вызовом `getUrl` базовый класс не проверяет, есть ли участник. Если наследник строит адрес только по идентификатору, метод возвращает ссылку и на участника, которого нет. Чтобы не возвращать такую ссылку, проверяйте в методе свойство `$model`.

## Примеры

**Пример.** Класс `DemoApiTeamEntity` строит адрес только для команды, которая есть в списке:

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
    echo $id . ': ' . var_export((new DemoApiTeamEntity($id))->getUrl(), true) . PHP_EOL;
}
```

Код выведет:

```text
7: '/teams/7/'
8: ''
```

## Смотрите также

- [EntityBase::getName](get-name.md)
- [EntityBase::exists](exists.md)
