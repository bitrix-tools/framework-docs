---
title: Записать параметр поля Field::setParameter
description: Метод Field::setParameter записывает параметр поля и возвращает объект поля. Параметры читают методы Field::getParameter и Field::hasParameter.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::setParameter` записывает параметр поля в массив `$initialParameters`. Параметры хранят настройки, которые поле не разбирает своими методами `configure*`.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function setParameter($name, $value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя параметра |
| value\* | `mixed` | Значение параметра |

Сигнатура PHP не объявляет типы `name` и `value`.

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжить цепочкой.

## Особенности

- Метод записывает значение по ключу `name`. Существующее значение с тем же ключом он заменяет.
- Значение хранится в том же массиве, что и параметры конструктора. Поэтому метод [hasParameter](has-parameter.md) видит и их.
- Тип значения метод не проверяет и сохраняет его как есть.

## Примеры

**Пример.** Код записывает параметр цепочкой и читает его:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = (new StringField('DEMO_CODE'))->setParameter('demo_size', 32);

echo $field->getParameter('demo_size');
```

Код выведет:

```text
32
```

## Смотрите также

- [Field::getParameter](get-parameter.md)
- [Field::hasParameter](has-parameter.md)
