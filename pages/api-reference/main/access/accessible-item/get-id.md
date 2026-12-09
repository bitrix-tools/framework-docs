---
title: Получить идентификатор объекта AccessibleItem::getId
description: Метод AccessibleItem::getId возвращает идентификатор объекта, доступ к которому проверяет контроллер доступа. Правило проверки может по нему найти данные объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessibleItem::getId` возвращает идентификатор объекта. Правило проверки получает объект в методе `execute` и может по идентификатору найти данные, от которых зависит доступ.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\AccessibleItem`:

```php
public function getId(): int;
```

## Возвращаемое значение

Метод возвращает идентификатор объекта целым числом.

## Особенности

Интерфейс не задает значение для нового объекта, у которого еще нет идентификатора. Например, `Bitrix\Main\UserField\Access\Model\UserFieldModel` создает такой объект методом `createNew`, и `getId` у него возвращает `0`.

## Примеры

**Пример.** Код создает модель пользовательского поля по идентификатору и новую модель без идентификатора и выводит их идентификаторы:

```php
<?php
use Bitrix\Main\UserField\Access\Model\UserFieldModel;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo UserFieldModel::createFromId(15)->getId() . PHP_EOL;
echo UserFieldModel::createNew()->getId() . PHP_EOL;
```

Код выведет `15` и `0`.

## Смотрите также

- [AccessibleItem::createFromId](create-from-id.md)
- [AccessibleUser::getUserId](../user/accessible-user/get-user-id.md)
