---
title: Проверить параметр поля Field::hasParameter
description: Метод Field::hasParameter проверяет, записан ли параметр поля с таким ключом. Проверка идет через array_key_exists, поэтому значение null тоже считается заданным.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::hasParameter` проверяет, есть ли у поля параметр с указанным ключом.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function hasParameter($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя параметра |

Сигнатура PHP не объявляет тип `name`.

## Возвращаемое значение

Метод возвращает `true`, если ключ есть в массиве параметров, и `false`, если ключа нет.

## Особенности

- Метод проверяет ключ через `array_key_exists`. Параметр со значением `null` считается заданным и дает `true`.
- Метод видит параметры, записанные методами [setParameter](set-parameter.md) и переданные конструктору в массиве `$parameters`.

## Примеры

**Пример.** Код проверяет заданный и незаданный параметр:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = (new StringField('DEMO_CODE'))->setParameter('demo_size', 32);

var_dump($field->hasParameter('demo_size'));
var_dump($field->hasParameter('demo_precision'));
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [Field::setParameter](set-parameter.md)
- [Field::getParameter](get-parameter.md)
