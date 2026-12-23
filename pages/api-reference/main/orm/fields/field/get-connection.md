---
title: Получить соединение поля Field::getConnection
description: Метод Field::getConnection возвращает соединение с базой данных. Сначала это соединение сущности, затем заданное в поле, затем соединение по умолчанию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::getConnection` возвращает соединение с базой данных для поля. Метод проверяет источники по порядку: соединение сущности, соединение, заданное методом [setConnection](set-connection.md), и соединение по умолчанию из `Application::getConnection()`.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function getConnection()
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\DB\Connection`.

## Особенности

- У привязанного поля всегда возвращается соединение сущности. Свое соединение поле в этом случае не отдает.
- Соединение сущности зависит от имени соединения, которое задает ORM-класс. Метод сущности описан на странице [Entity::getConnection](../../entity/get-connection.md).

## Примеры

**Пример.** Код сравнивает соединение поля с соединением сущности и с соединением по умолчанию:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$entity = UserTable::getEntity();
var_dump($entity->getField('LOGIN')->getConnection() === $entity->getConnection());

$field = new StringField('DEMO_CODE');
var_dump($field->getConnection() === Application::getConnection());
```

Код выведет:

```text
bool(true)
bool(true)
```

## Смотрите также

- [Field::setConnection](set-connection.md)
- [Entity::getConnection](../../entity/get-connection.md)
