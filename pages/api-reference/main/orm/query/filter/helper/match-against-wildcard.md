---
title: Собрать строку полнотекстового поиска Helper::matchAgainstWildcard
description: Метод Helper::matchAgainstWildcard разбивает фразу на слова, отбрасывает короткие и собирает строку полнотекстового поиска, в которой должны найтись все слова.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Helper::matchAgainstWildcard` собирает из фразы пользователя строку для полнотекстового поиска [ConditionTree::whereMatch](../condition-tree/where-match.md). По такой строке база данных ищет записи со всеми словами фразы, по умолчанию — по началу слова.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Filter\Helper`:

```php
public static function matchAgainstWildcard($phrase, $wildcard = '*', $minTokenSize = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| phrase\* | `string` | Задает фразу пользователя |
| wildcard | `string` | Задает поиск по началу слова. По умолчанию — `'*'`. Любое другое значение, например `''`, включает поиск слова целиком |
| minTokenSize | `int`, `null` | Задает минимальную длину слова в символах. По умолчанию — `null`, тогда метод берет длину из [getMinTokenSize](get-min-token-size.md). Значение `0` работает так же, как `null` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает строку поиска. Он получает слова из [parseFulltextPhrase](parse-fulltext-phrase.md), а вспомогательный класс SQL соединения добавляет к ним операторы поиска.

| Реализация | Строка для слов `kilo` и `gram` |
| --- | --- |
| `MysqliSqlHelper` | `(+kilo* +gram*)`, без поиска по началу — `(+kilo +gram)` |
| `PgsqlSqlHelper` | `(kilo:* & gram:*)`, без поиска по началу — `(kilo & gram)` |

Если во фразе нет слов нужной длины, метод возвращает пустую строку.

## Особенности

- Метод берет синтаксис поиска у соединения по умолчанию `Application::getConnection()`, а не у соединения ORM-класса.
- Метод не меняет регистр слов и удаляет только точные повторы. Слова `Kg` и `kg` останутся оба.
- Слова содержат только буквы, цифры и знак подчеркивания. Знаки препинания, дефисы и кавычки из фразы в строку не попадают.
- Метод отбрасывает числа по тому же правилу длины, что и слова.

## Примеры

**Пример.** Код собирает строку поиска с параметрами по умолчанию, без поиска по началу слова, с минимальной длиной в два символа и для фразы только из коротких слов:

```php
<?php
use Bitrix\Main\ORM\Query\Filter\Helper;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(
    Helper::matchAgainstWildcard('Kilo-gram, kg 10'),
    Helper::matchAgainstWildcard('Kilo-gram, kg 10', ''),
    Helper::matchAgainstWildcard('Kilo-gram, kg 10', '*', 2),
    Helper::matchAgainstWildcard('kg 10')
);
```

На сайте с MySQL код выведет:

```text
string(15) "(+Kilo* +gram*)"
string(13) "(+Kilo +gram)"
string(25) "(+Kilo* +gram* +kg* +10*)"
string(0) ""
```

## Смотрите также

- [ConditionTree::whereMatch](../condition-tree/where-match.md)
- [Helper::parseFulltextPhrase](parse-fulltext-phrase.md)
- [SqlHelper::getMatchAndExpression](../../../../db/sql-helper/get-match-and-expression.md)
