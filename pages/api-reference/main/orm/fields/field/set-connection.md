---
title: Задать соединение поля Field::setConnection
description: Метод Field::setConnection записывает соединение с базой данных для поля. Его читает метод Field::getConnection, если поле не привязано к сущности.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::setConnection` записывает соединение с базой данных. Метод [getConnection](get-connection.md) берет это соединение, когда поле не привязано к сущности.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function setConnection($connection)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection\* | `Bitrix\Main\DB\Connection` | Соединение с базой данных |

Сигнатура PHP не объявляет тип `connection`.

## Возвращаемое значение

Метод ничего не возвращает, поэтому в цепочку вызовов он не встает.

## Особенности

- У привязанного к сущности поля соединение задает сущность. Записанное через метод соединение в этом случае не используется.
- Соединение можно передать в конструктор ключом `connection` массива параметров.

## Примеры

**Пример.** Код записывает соединение и проверяет, что метод вернул именно его:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();

$field = new StringField('DEMO_CODE');
$field->setConnection($connection);

var_dump($field->getConnection() === $connection);
```

Код выведет:

```text
bool(true)
```

## Смотрите также

- [Field::getConnection](get-connection.md)
