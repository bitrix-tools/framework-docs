---
title: Проверить номер PhoneNumber::isValid
description: Метод PhoneNumber::isValid возвращает true, если метод Parser::parse разобрал номер и определил его тип по правилам нумерации страны.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::isValid` проверяет, что метод [Parser::parse](../parser/parse.md) разобрал номер. Вызывайте его перед чтением страны, национального номера и других частей номера.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function isValid()
```

## Возвращаемое значение

Метод возвращает `true`, если метод `Parser::parse` определил страну, проверил номер по правилам нумерации страны и нашел тип номера из [getNumberType](get-number-type.md#types). В остальных случаях метод возвращает `false`. Причины, по которым номер не проходит проверку, перечислены на странице [Parser::parse](../parser/parse.md).

У объекта, созданного через `new`, метод возвращает `false`.

## Примеры

**Пример.** Код проверяет три строки по британским правилам:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$parser = Parser::getInstance();

foreach (['020 0000 0000', '+1 202 555 0000', '555-01'] as $rawNumber)
{
    $number = $parser->parse($rawNumber, 'GB');
    echo $rawNumber . ': ' . ($number->isValid() ? 'valid' : 'invalid') . PHP_EOL;
}
```

Код выведет:

```text
020 0000 0000: valid
+1 202 555 0000: valid
555-01: invalid
```

## Смотрите также

- [Parser::parse](../parser/parse.md)
- [PhoneNumber::setValid](set-valid.md)
