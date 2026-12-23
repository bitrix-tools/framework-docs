---
title: Задать имя поля Field::setName
description: Метод Field::setName меняет имя поля. Метод ничего не возвращает, поэтому в цепочку вызовов он не встает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::setName` меняет имя поля. Метод только записывает новое имя в объект поля.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function setName($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Новое имя поля |

Сигнатура PHP не объявляет тип `name`.

## Возвращаемое значение

Метод ничего не возвращает, поэтому в цепочку вызовов он не встает.

## Особенности

- Метод не меняет ключ поля в сущности. Сущность хранит поля по имени, которое было при разборе `getMap`, поэтому после смены имени поле в сущности находится по старому ключу.
- Метод не сбрасывает заголовок, который уже вычислен методом [getTitle](get-title.md).

## Примеры

**Пример.** Код меняет имя поля и выводит новое имя и результат вызова метода:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new StringField('DEMO_CODE');
$result = $field->setName('DEMO_NAME');

echo $field->getName() . "\n";
var_dump($result);
```

Код выведет:

```text
DEMO_NAME
NULL
```

## Смотрите также

- [Field::getName](get-name.md)
