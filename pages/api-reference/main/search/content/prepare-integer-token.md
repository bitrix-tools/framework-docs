---
title: Подготовить число для поискового индекса Content::prepareIntegerToken
description: Метод Content::prepareIntegerToken дополняет число нулями слева до минимальной длины слова полнотекстового поиска.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Content::prepareIntegerToken` дополняет число нулями слева до минимальной длины слова. Без нулей короткое число, например идентификатор `7`, не попадет в полнотекстовый индекс. Метод [Helper::getMinTokenSize](../../orm/query/filter/helper/get-min-token-size.md) возвращает минимальную длину, по умолчанию — `3`.

Сигнатура метода в классе `Bitrix\Main\Search\Content`:

```php
public static function prepareIntegerToken($token)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| token\* | `int` или `string` | Задает целое неотрицательное число или строку из цифр |

Типы в таблице описывают назначение аргумента. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает строку с числом. Если число не короче минимальной длины, метод не добавляет нули.

## Особенности

Метод приводит значение к целому числу функцией `intval` и не проверяет его. Поэтому:

- текст превращается в ноль, например `'kg'` — в `'000'`,
- ведущие нули исходной строки теряются, например `'0000123'` превращается в `'123'`,
- число больше `PHP_INT_MAX` превращается в `PHP_INT_MAX`.

Если значение пришло от пользователя, сначала проверьте его методом [isIntegerToken](is-integer-token.md). Не передавайте в этот метод длинные строки цифр и строки, где важны ведущие нули, например номера телефонов.

## Примеры

**Пример.** Код готовит короткое и длинное число:

```php
<?php
use Bitrix\Main\Search\Content;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(Content::prepareIntegerToken(7));
var_dump(Content::prepareIntegerToken(1500));
```

Если минимальная длина слова — `3`, код выведет:

```text
string(3) "007"
string(4) "1500"
```

## Смотрите также

- [Content::isIntegerToken](is-integer-token.md)
- [Content::prepareStringToken](prepare-string-token.md)
- [Helper::getMinTokenSize](../../orm/query/filter/helper/get-min-token-size.md)
