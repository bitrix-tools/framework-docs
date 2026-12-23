---
title: Получить идентификатор участника EntityBase::getId
description: Метод EntityBase::getId возвращает идентификатор участника интерфейса настройки прав — число, которое передали в конструктор.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityBase::getId` возвращает идентификатор участника. Метод [getMetaData](get-meta-data.md) записывает его в ключ `id`.

Сигнатура метода в классе `Bitrix\Main\UI\AccessRights\Entity\EntityBase`:

```php
public function getId(): int
```

## Возвращаемое значение

Метод возвращает целое число, которое передали в [конструктор](construct.md).

## Особенности

- Метод не проверяет, есть ли участник с таким идентификатором. Для проверки вызовите метод [exists](exists.md).
- Идентификатор не содержит тип участника. У группы и пользователя он может совпадать, поэтому храните вместе с ним код доступа или тип.

## Примеры

**Пример.** Код создает двух участников класса `Group`, который наследует `EntityBase`. Группы с идентификатором `999999999` на сайте нет, но метод возвращает и ее идентификатор:

```php
<?php
use Bitrix\Main\UI\AccessRights\Entity\Group;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach ([1, 999999999] as $id)
{
    $group = new Group($id);

    echo $group->getId() . ': ' . var_export($group->exists(), true) . PHP_EOL;
}
```

Код выведет:

```text
1: true
999999999: false
```

## Смотрите также

- [EntityBase::getType](get-type.md)
- [EntityBase::exists](exists.md)
