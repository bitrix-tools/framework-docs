---
title: Получить идентификатор участника AccessRightEntityInterface::getId
description: Метод AccessRightEntityInterface::getId возвращает идентификатор участника интерфейса настройки прав — число, которое передали в конструктор.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessRightEntityInterface::getId` возвращает идентификатор участника, например идентификатор пользователя или группы.

Сигнатура метода в интерфейсе `Bitrix\Main\UI\AccessRights\Entity\AccessRightEntityInterface`:

```php
public function getId(): int;
```

## Возвращаемое значение

Метод возвращает целое число, которое передали в конструктор. Метод класса [EntityBase](../entity-base/index.md) не проверяет, есть ли участник с таким идентификатором, — это делает метод [exists](exists.md).

У объединений вроде «Всем сотрудникам» код доступа может быть без числа, например `AE`. Тогда класс [AccessCode](../../../../access/access-code/index.md) возвращает идентификатор `0`, и метод `getId` тоже возвращает `0`.

## Примеры

**Пример.** Код получает участников по кодам доступа `AE` и `AE15` и выводит их идентификаторы:

```php
<?php
use Bitrix\Main\Access\AccessCode;
use Bitrix\Main\UI\AccessRights\DataProvider;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$provider = new DataProvider();

foreach (['AE', 'AE15'] as $code)
{
    $accessCode = new AccessCode($code);
    $entity = $provider->getEntity($accessCode->getEntityType(), $accessCode->getEntityId());

    echo $code . ': ' . $entity->getId() . PHP_EOL;
}
```

Код выведет:

```text
AE: 0
AE15: 15
```

## Смотрите также

- [AccessRightEntityInterface::exists](exists.md)
- [AccessCode::getEntityId](../../../../access/access-code/get-entity-id.md)
