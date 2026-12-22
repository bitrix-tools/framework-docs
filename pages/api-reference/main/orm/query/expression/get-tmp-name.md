---
title: Получить временное имя поля Expression::getTmpName
description: Статический метод Expression::getTmpName возвращает случайное имя поля-выражения — букву A, шесть случайных символов, подчеркивание и окончание в верхнем регистре.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Expression::getTmpName` возвращает случайное имя для поля-выражения. Методы класса вызывают его, если имя поля не задано. Имя состоит из буквы `A`, шести случайных латинских букв и цифр, подчеркивания и окончания. Метод переводит имя в верхний регистр, например `A3HRRZB_COUNT`.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Expression`:

```php
public static function getTmpName($postfix)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| postfix\* | `string` | Задает окончание имени, например `COUNT`. Метод переводит его в верхний регистр |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку вида `A<шесть символов>_<окончание>`. Метод получает случайную часть вызовом [Random::getString](../../../security/random/get-string.md).

## Особенности

Каждый вызов возвращает новое имя. Не обращайтесь к полю с временным именем по имени. Задайте имя ключом `select`, аргументом [Query::expr](../query/expr.md) или методом [setAlias](set-alias.md).

## Примеры

**Пример.** Код получает временное имя и проверяет его формат:

```php
<?php
use Bitrix\Main\ORM\Query\Expression;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$name = Expression::getTmpName('total');

echo preg_match('/^A[0-9A-Z]{6}_TOTAL$/', $name) ? 'A??????_TOTAL' : $name;
```

Код выведет `A??????_TOTAL`.

Знаки вопроса заменяют случайную часть имени, потому что она меняется при каждом вызове.

## Смотрите также

- [Expression::setAlias](set-alias.md)
- [Random::getString](../../../security/random/get-string.md)
