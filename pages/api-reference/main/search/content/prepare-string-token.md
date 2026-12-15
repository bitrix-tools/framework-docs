---
title: Подготовить текст для поискового индекса Content::prepareStringToken
description: Метод Content::prepareStringToken преобразует латинские буквы текста шифром ROT13, чтобы база данных не отбросила слова по списку стоп-слов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Content::prepareStringToken` преобразует текст шифром ROT13 — заменяет каждую латинскую букву буквой через 13 позиций в алфавите.

База данных не индексирует слова из списка стоп-слов. После замены слова от трех букв из стандартного списка InnoDB в MySQL не совпадают с этим списком, и база данных их индексирует. Например, стоп-слово `the` превращается в `gur`.

Сигнатура метода в классе `Bitrix\Main\Search\Content`:

```php
public static function prepareStringToken($token)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| token\* | `string` | Задает слово или текст из нескольких слов |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает преобразованную строку той же длины.

## Особенности

- Метод меняет только латинские буквы и сохраняет их регистр. Русские буквы, цифры, пробелы и знаки препинания остаются прежними.
- Повторный вызов возвращает исходный текст. Следите, чтобы код не преобразовал одну строку дважды.
- Преобразуйте этим методом и текст индекса, и строку поиска.
- После преобразования добавьте операторы поиска методом [Helper::matchAgainstWildcard](../../orm/query/filter/helper/match-against-wildcard.md).

## Примеры

**Пример.** Код преобразует текст, а потом получает исходный повторным вызовом:

```php
<?php
use Bitrix\Main\Search\Content;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$token = Content::prepareStringToken('The вес 10 kg');

echo $token . PHP_EOL;
echo Content::prepareStringToken($token);
```

Код выведет:

```text
Gur вес 10 xt
The вес 10 kg
```

## Смотрите также

- [Content::prepareIntegerToken](prepare-integer-token.md)
- [Helper::matchAgainstWildcard](../../orm/query/filter/helper/match-against-wildcard.md)
