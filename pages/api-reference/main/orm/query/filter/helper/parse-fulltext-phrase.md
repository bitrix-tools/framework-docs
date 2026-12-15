---
title: Разбить фразу для полнотекстового поиска Helper::parseFulltextPhrase
description: Метод Helper::parseFulltextPhrase разбивает фразу на слова, отбрасывает слова короче минимальной длины и возвращает группу слов для поиска.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Helper::parseFulltextPhrase` разбивает фразу на слова методом [splitWords](split-words.md) и отбрасывает слова короче минимальной длины. Метод [matchAgainstWildcard](match-against-wildcard.md) собирает из результата строку поиска. Вызовите `parseFulltextPhrase` сами, если строку поиска нужно собрать по-своему.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Filter\Helper`:

```php
public static function parseFulltextPhrase($phrase, $minTokenSize = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| phrase\* | `string` | Задает фразу пользователя |
| minTokenSize | `int`, `null` | Задает минимальную длину слова в символах. По умолчанию — `null`, тогда метод берет длину из [getMinTokenSize](get-min-token-size.md). Значение `0` работает так же, как `null` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает массив групп слов. Группа — массив слов, которые должны найтись вместе.

- Если во фразе есть слова нужной длины, массив содержит одну группу с ключом `0`.
- Если подходящих слов нет, метод возвращает пустой массив.

Метод сохраняет ключи слов, которые вернул [splitWords](split-words.md), и не перенумеровывает их. Поэтому в ключах бывают пропуски. Чтобы получить список с ключами по порядку, передайте группу в функцию PHP `array_values`.

## Особенности

Метод считает длину слова в символах функцией `mb_strlen`, поэтому кириллическое слово из трех букв проходит порог `3`. Метод отбрасывает числа по тому же правилу длины, что и слова.

## Примеры

**Пример.** Код разбивает фразу, где одно слово короче трех символов, и фразу только из коротких слов:

```php
<?php
use Bitrix\Main\ORM\Query\Filter\Helper;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(
    Helper::parseFulltextPhrase('Kilo-gram, kg кило'),
    Helper::parseFulltextPhrase('kg 10')
);
```

Код выведет:

```text
array(1) {
  [0]=>
  array(3) {
    [0]=>
    string(4) "Kilo"
    [1]=>
    string(4) "gram"
    [4]=>
    string(8) "кило"
  }
}
array(0) {
}
```

## Смотрите также

- [Helper::matchAgainstWildcard](match-against-wildcard.md)
- [Helper::splitWords](split-words.md)
