---
title: Helper — подготовка строки полнотекстового поиска
description: Класс Bitrix\Main\ORM\Query\Filter\Helper разбивает фразу пользователя на слова, отбрасывает короткие и собирает строку для полнотекстового поиска whereMatch.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Query\Filter`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Helper` готовит фразу пользователя для полнотекстового поиска. Метод [ConditionTree::whereMatch](../condition-tree/where-match.md) передает строку поиска в базу данных как есть. Метод [matchAgainstWildcard](match-against-wildcard.md) собирает такую строку из произвольной фразы. Он разбивает фразу на слова, отбрасывает слова короче минимальной длины и добавляет операторы поиска для базы данных.

Остальные методы — шаги той же обработки. Вызывайте их, если строку поиска нужно собрать по-своему.

Все методы класса статические.

Старое имя класса `Bitrix\Main\Entity\Query\Filter\Helper` работает как псевдоним.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [matchAgainstWildcard](match-against-wildcard.md) | Собирает из фразы строку полнотекстового поиска | |
| [parseFulltextPhrase](parse-fulltext-phrase.md) | Разбивает фразу на слова и отбрасывает короткие | |
| [getMinTokenSize](get-min-token-size.md) | Возвращает минимальную длину слова для поиска | |
| [splitWords](split-words.md) | Разбивает строку на слова | |

## Константы

| Константа | Значение | Описание |
| --- | --- | --- |
| `Helper::FT_MIN_TOKEN_SIZE` | `3` | Минимальная длина слова по умолчанию. Метод [getMinTokenSize](get-min-token-size.md) возвращает ее, если в настройках соединения нет параметра `ft_min_token_size` |

**Пример.** Код собирает строку поиска из фразы пользователя и строит запрос с условием `whereMatch`. Код не выполняет запрос, а только проверяет его SQL:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\Filter\Helper;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$search = Helper::matchAgainstWildcard('Kilo-gram, kg');
echo $search . "\n";

if ($search !== '')
{
    $sql = LanguageTable::query()
        ->setSelect(['LID'])
        ->whereMatch('NAME', $search)
        ->getQuery()
    ;

    echo str_contains($sql, "AGAINST ('" . $search . "' IN BOOLEAN MODE)") ? 'match query' : 'other';
}
```

На сайте с MySQL код выведет:

```text
(+Kilo* +gram*)
match query
```

Слово `kg` короче трех символов, поэтому в строку поиска не попало.

## Смотрите также

- [ConditionTree::whereMatch](../condition-tree/where-match.md)
- [ConditionTree::whereNotMatch](../condition-tree/where-not-match.md)
- [SqlHelper::getMatchAndExpression](../../../../db/sql-helper/get-match-and-expression.md)
