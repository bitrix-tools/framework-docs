---
title: Проверить, состоит ли значение из цифр Content::isIntegerToken
description: Метод Content::isIntegerToken проверяет, состоит ли значение только из цифр, и возвращает 1 или 0.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Content::isIntegerToken` проверяет, состоит ли значение только из цифр от `0` до `9`. По результату код выбирает, каким методом подготовить значение — [prepareIntegerToken](prepare-integer-token.md) или [prepareStringToken](prepare-string-token.md).

Сигнатура метода в классе `Bitrix\Main\Search\Content`:

```php
public static function isIntegerToken($token)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| token\* | `int` или `string` | Задает значение для проверки |

Типы в таблице описывают назначение аргумента. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает `1`, если значение состоит только из цифр, иначе — `0`. Это результат функции PHP `preg_match`, а не `bool`. Не сравнивайте его с `true` и `false` оператором `===`.

## Особенности

- Для пустой строки, отрицательного и дробного числа метод возвращает `0`.
- Метод не убирает пробелы по краям. Для строки `' 7'` он возвращает `0`, поэтому сначала вызовите функцию `trim`.
- Один перевод строки в конце не влияет на результат. Для строки `"7\n"` метод возвращает `1`.
- Метод не ограничивает длину числа.

## Примеры

**Пример.** Код проверяет число, отрицательное число и текст:

```php
<?php
use Bitrix\Main\Search\Content;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(Content::isIntegerToken('7'));
var_dump(Content::isIntegerToken('-7'));
var_dump(Content::isIntegerToken('7 kg'));
```

Код выведет:

```text
int(1)
int(0)
int(0)
```

## Смотрите также

- [Content::prepareIntegerToken](prepare-integer-token.md)
- [Content::canUseFulltextSearch](can-use-fulltext-search.md)
