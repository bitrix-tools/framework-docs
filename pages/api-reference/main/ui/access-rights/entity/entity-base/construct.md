---
title: Создать участника по идентификатору EntityBase::__construct
description: Конструктор EntityBase::__construct запоминает идентификатор участника интерфейса настройки прав и сразу загружает его данные методом loadModel.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `EntityBase::__construct` запоминает идентификатор участника и сразу вызывает защищенный метод `loadModel`, который загружает данные. Класс абстрактный, поэтому вызывайте конструктор наследника.

Сигнатура конструктора в классе `Bitrix\Main\UI\AccessRights\Entity\EntityBase`:

```php
public function __construct(int $id)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `int` | Задает идентификатор участника, например идентификатор записи в таблице своего модуля |

## Особенности

- Конструктор не проверяет, есть ли участник. Если метод `loadModel` не нашел данные, конструктор все равно создает объект, а метод [exists](exists.md) возвращает `false`.
- Метод `loadModel` выполняется внутри конструктора базового класса. Если наследник объявляет свой конструктор, заполните свойства, которые нужны методу `loadModel`, до вызова `parent::__construct`.
- Интерфейс [AccessRightEntityInterface](../access-right-entity-interface/construct.md) объявляет конструктор с одним параметром `id`. Дополнительные параметры в конструкторе наследника задавайте со значениями по умолчанию, иначе PHP остановит выполнение с ошибкой совместимости.
- Базовый класс не кеширует данные. Если код создает много объектов с одинаковыми идентификаторами, храните загруженные данные в статическом свойстве наследника. Например, так делают классы `User` и `Group`.

## Примеры

**Пример.** Класс `DemoApiTeamEntity` получает список команд вторым параметром конструктора. PHP записывает список в свойство `$teams` до вызова `parent::__construct`, поэтому метод `loadModel` уже может его прочитать:

```php
<?php
use Bitrix\Main\Access\AccessCode;
use Bitrix\Main\UI\AccessRights\Entity\EntityBase;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoApiTeamEntity extends EntityBase
{
    public function __construct(int $id, private array $teams = [])
    {
        parent::__construct($id);
    }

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
        return '';
    }

    public function getAvatar(int $width = 58, int $height = 58): ?string
    {
        return null;
    }

    protected function loadModel()
    {
        if (isset($this->teams[$this->id]))
        {
            $this->model = ['NAME' => $this->teams[$this->id]];
        }
    }
}

$teams = [7 => 'Команда поддержки'];

echo (new DemoApiTeamEntity(7, $teams))->getName() . PHP_EOL;
var_export((new DemoApiTeamEntity(8, $teams))->exists());
```

Код выведет:

```text
Команда поддержки
false
```

## Смотрите также

- [Что реализует наследник](index.md#extend)
- [EntityBase::exists](exists.md)
