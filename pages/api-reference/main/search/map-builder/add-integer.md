---
title: Добавить число в строку индекса MapBuilder::addInteger
description: Метод MapBuilder::addInteger дополняет число нулями слева до минимальной длины слова и добавляет его в строку поискового индекса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `MapBuilder::addInteger` добавляет в строку индекса число, например идентификатор записи. Метод дополняет число нулями слева методом [Content::prepareIntegerToken](../content/prepare-integer-token.md), чтобы база данных проиндексировала короткие числа.

Сигнатура метода в классе `Bitrix\Main\Search\MapBuilder`:

```php
public function addInteger($token)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| token\* | `int` или `string` | Задает число. Значение должно состоять только из цифр |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `MapBuilder`, чтобы продолжить цепочку вызовов.

## Особенности

- Метод пропускает значение со знаком минуса, пробелом или буквами.
- Ведущие нули пропадают. Значение `00012345` попадет в строку как `12345`.
- Значение `null` метод пропускает, но PHP 8.1 и новее выводит предупреждение `Deprecated`.

## Примеры

**Пример.** Код добавляет несколько значений. Значения `12a` и `-5` не попадают в строку:

```php
<?php
use Bitrix\Main\Search\MapBuilder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo MapBuilder::create()
    ->addInteger(7)
    ->addInteger('12a')
    ->addInteger(12345)
    ->addInteger('-5')
    ->addInteger(0)
    ->build()
;
```

На сайте, где минимальная длина слова — `3`, код выведет `007 12345 000`.

## Смотрите также

- [MapBuilder::build](build.md)
- [Content::prepareIntegerToken](../content/prepare-integer-token.md)
