---
title: Получить название участника EntityBase::getName
description: Абстрактный метод EntityBase::getName возвращает название участника интерфейса настройки прав. Наследник берет название из данных, которые загрузил метод loadModel.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityBase::getName` возвращает название участника, которое интерфейс настройки прав показывает в роли. Метод абстрактный — наследник обязан его реализовать. Чтобы собрать данные участника, метод [getMetaData](get-meta-data.md) вызывает `getName` и записывает результат в ключ `name`.

Сигнатура метода в классе `Bitrix\Main\UI\AccessRights\Entity\EntityBase`:

```php
abstract public function getName(): string
```

## Возвращаемое значение

Метод возвращает строку с названием. Если участника нет, верните пустую строку. Например, так делают классы `User` и `Group`.

Какие названия возвращают классы ядра — на странице [AccessRightEntityInterface::getName](../access-right-entity-interface/get-name.md).

## Особенности

- Берите название из свойства `$model`, которое заполнил метод `loadModel`. Перед чтением проверяйте, что свойство не пустое. Сигнатура объявляет тип возврата `string`, поэтому при значении `null` PHP выбрасывает `TypeError`.
- Возвращайте название без HTML-экранирования. Код, который выводит название на страницу, экранирует строку функцией `htmlspecialcharsbx`.

## Примеры

**Пример.** Класс `DemoApiTeamEntity` возвращает название команды, а для команды, которой нет, — пустую строку. Код экранирует название перед выводом:

```php
<?php
use Bitrix\Main\Access\AccessCode;
use Bitrix\Main\UI\AccessRights\Entity\EntityBase;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoApiTeamEntity extends EntityBase
{
    private const TEAMS = [
        7 => 'Поддержка & развитие',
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

echo htmlspecialcharsbx((new DemoApiTeamEntity(7))->getName()) . PHP_EOL;
var_export((new DemoApiTeamEntity(8))->getName());
```

Код выведет:

```text
Поддержка &amp; развитие
''
```

## Смотрите также

- [EntityBase::getMetaData](get-meta-data.md)
- [EntityBase::exists](exists.md)
