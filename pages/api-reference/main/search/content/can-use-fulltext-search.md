---
title: Проверить, подходит ли строка для полнотекстового поиска Content::canUseFulltextSearch
description: Метод Content::canUseFulltextSearch проверяет, достаточно ли длинная строка для полнотекстового поиска. С типами TYPE_INTEGER и TYPE_MIXED подходят и короткие числа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Content::canUseFulltextSearch` проверяет, что строка не короче минимальной длины слова для полнотекстового поиска. Метод [Helper::getMinTokenSize](../../orm/query/filter/helper/get-min-token-size.md) возвращает минимальную длину, по умолчанию — `3`. Вызывайте метод `canUseFulltextSearch` до запроса, чтобы не искать по слишком короткой строке.

Сигнатура метода в классе `Bitrix\Main\Search\Content`:

```php
public static function canUseFulltextSearch($token, $type = self::TYPE_STRING)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

#|
|| Параметр | Тип | Описание ||
|| token\* | `int` или `string` | Задает строку поиска ||
|| type | `int` | Задает тип содержимого — константу класса:

- `Content::TYPE_STRING` — метод проверяет только длину строки,
- `Content::TYPE_INTEGER` и `Content::TYPE_MIXED` — метод проверяет длину, но разрешает строку из цифр любой длины.

По умолчанию — `Content::TYPE_STRING` ||
|#

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает `true`, если строка подходит для поиска, иначе — `false`.

## Особенности

- С типом `TYPE_INTEGER` метод не требует, чтобы значение было числом. Текст достаточной длины тоже дает `true`. Проверяйте число методом [isIntegerToken](is-integer-token.md).
- Если метод разрешил короткое число, дополните его нулями методом [prepareIntegerToken](prepare-integer-token.md). Без нулей метод [Helper::matchAgainstWildcard](../../orm/query/filter/helper/match-against-wildcard.md) отбросит такое число.
- Метод считает длину всей строки вместе с пробелами, а не каждого слова. Для строки `'a b'` он вернет `true`, хотя слов нужной длины в ней нет. Поэтому проверяйте, что метод `matchAgainstWildcard` вернул непустую строку.
- Метод не проверяет, есть ли у колонки таблицы полнотекстовый индекс.

## Примеры

**Пример.** Код проверяет слово, короткое слово и короткое число с двумя типами содержимого:

```php
<?php
use Bitrix\Main\Search\Content;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(Content::canUseFulltextSearch('gram'));
var_dump(Content::canUseFulltextSearch('kg'));
var_dump(Content::canUseFulltextSearch('7'));
var_dump(Content::canUseFulltextSearch('7', Content::TYPE_MIXED));
```

Если минимальная длина слова — `3`, код выведет:

```text
bool(true)
bool(false)
bool(false)
bool(true)
```

## Смотрите также

- [Content::isIntegerToken](is-integer-token.md)
- [Helper::matchAgainstWildcard](../../orm/query/filter/helper/match-against-wildcard.md)
- [ConditionTree::whereMatch](../../orm/query/filter/condition-tree/where-match.md)
