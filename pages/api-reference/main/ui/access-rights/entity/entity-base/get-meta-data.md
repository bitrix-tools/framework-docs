---
title: Получить данные участника EntityBase::getMetaData
description: Метод EntityBase::getMetaData собирает тип, идентификатор, название, адрес страницы и аватар участника интерфейса настройки прав в один массив.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityBase::getMetaData` собирает данные участника в один массив. Модули передают такой массив в интерфейс настройки прав, чтобы показать участников роли. Например, так делают модули `catalog`, `crm`, `mail`, `sender` и `tasks`.

Сигнатура метода в классе `Bitrix\Main\UI\AccessRights\Entity\EntityBase`:

```php
public function getMetaData(): array
```

## Возвращаемое значение

Метод возвращает массив с ключами:

| Ключ | Тип | Описание |
| --- | --- | --- |
| `type` | `string` | Тип участника — результат метода [getType](get-type.md) |
| `id` | `int` | Идентификатор участника — результат метода [getId](get-id.md) |
| `name` | `string` | Название участника — результат метода [getName](get-name.md) |
| `url` | `string` | Адрес страницы участника — результат метода [getUrl](get-url.md) |
| `avatar` | `string` или `null` | Адрес аватара — результат метода [getAvatar](get-avatar.md) без аргументов |

## Особенности

- Метод не проверяет, есть ли участник. Для участника, которого нет, метод тоже возвращает массив со всеми ключами. Перед вызовом проверьте участника методом [exists](exists.md).
- Метод не запоминает результат. При каждом вызове он заново обращается к методам наследника.
- Чтобы добавить в массив свои ключи, переопределите метод и дополните результат `parent::getMetaData()`.

## Примеры

**Пример.** Класс `DemoApiTeamEntity` задает название, адрес и аватар команды, а метод `getMetaData` собирает их в массив:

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
        return $this->model ? '/images/team.png' : null;
    }

    protected function loadModel()
    {
        if (isset(self::TEAMS[$this->id]))
        {
            $this->model = ['NAME' => self::TEAMS[$this->id]];
        }
    }
}

var_export((new DemoApiTeamEntity(7))->getMetaData());
```

Код выведет:

```text
array (
  'type' => 'other',
  'id' => 7,
  'name' => 'Команда поддержки',
  'url' => '/teams/7/',
  'avatar' => '/images/team.png',
)
```

## Смотрите также

- [EntityBase::exists](exists.md)
- [DataProvider::getEntity](../../data-provider/get-entity.md)
