---
title: Content — подготовка текста для поискового индекса
description: Класс Bitrix\Main\Search\Content готовит текст и числа для полнотекстового индекса и проверяет, достаточно ли длинная строка для поиска.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Search`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Content` готовит значения для колонки с полнотекстовым индексом. Он решает две задачи:

- преобразует слова, чтобы база данных не отбросила их по списку стоп-слов,
- дополняет короткие числа нулями, чтобы их длина была не меньше минимальной длины слова в индексе.

Преобразуйте одинаково и текст, который записываете в индекс, и строку, которую ищете. Иначе поиск ничего не найдет. Например, поисковый индекс пользователей главного модуля хранит текст в таком виде. Класс `Bitrix\Main\Search\MapBuilder` тоже готовит такой текст — он собирает строку индекса из текста, чисел, телефонов и адресов почты.

Если колонка хранит обычный текст без преобразования, класс `Content` не нужен. Подготовьте строку поиска для такой колонки методом [Helper::matchAgainstWildcard](../../orm/query/filter/helper/match-against-wildcard.md).

Все методы класса статические.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [prepareStringToken](prepare-string-token.md) | Преобразует текст шифром ROT13 | |
| [prepareIntegerToken](prepare-integer-token.md) | Дополняет число нулями слева до минимальной длины слова | |
| [isIntegerToken](is-integer-token.md) | Проверяет, состоит ли значение только из цифр | |
| [canUseFulltextSearch](can-use-fulltext-search.md) | Проверяет, достаточно ли длинная строка для полнотекстового поиска | |

## Константы

Константы задают тип содержимого для метода [canUseFulltextSearch](can-use-fulltext-search.md). С типами `TYPE_INTEGER` и `TYPE_MIXED` метод работает одинаково.

| Константа | Значение | Описание |
| --- | --- | --- |
| `Content::TYPE_STRING` | `1` | Строка. Метод проверяет только длину |
| `Content::TYPE_INTEGER` | `2` | Число. Значение из цифр подходит при любой длине |
| `Content::TYPE_MIXED` | `3` | Строка или число. Значение из цифр подходит при любой длине |

**Пример.** Функция готовит строку, которую ввел пользователь, для поиска по индексу, который заполнили с помощью `Content`. Для слишком короткой строки функция возвращает пустую строку:

```php
<?php
use Bitrix\Main\ORM\Query\Filter\Helper;
use Bitrix\Main\Search\Content;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$prepareSearch = static function (string $phrase): string
{
    $phrase = trim($phrase);

    if (!Content::canUseFulltextSearch($phrase, Content::TYPE_MIXED))
    {
        return '';
    }

    $token = Content::isIntegerToken($phrase)
        ? Content::prepareIntegerToken($phrase)
        : Content::prepareStringToken($phrase)
    ;

    return Helper::matchAgainstWildcard($token);
};

var_dump($prepareSearch('Kilo gram'));
var_dump($prepareSearch('7'));
var_dump($prepareSearch('kg'));
```

На сайте с MySQL, где минимальная длина слова — `3`, код выведет:

```text
string(15) "(+Xvyb* +tenz*)"
string(7) "(+007*)"
string(0) ""
```

Передайте непустую строку методу [ConditionTree::whereMatch](../../orm/query/filter/condition-tree/where-match.md).

## Смотрите также

- [Helper](../../orm/query/filter/helper/index.md)
- [ConditionTree::whereMatch](../../orm/query/filter/condition-tree/where-match.md)
