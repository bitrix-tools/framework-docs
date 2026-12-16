---
title: Проверить знак плюс PhoneNumber::hasPlus
description: Метод PhoneNumber::hasPlus возвращает true, если исходная строка номера начиналась со знака + и кода страны.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::hasPlus` проверяет, начиналась ли исходная строка со знака `+` перед кодом страны. Признак влияет на результат [PhoneNumber::format](format.md) без аргументов.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function hasPlus()
```

## Возвращаемое значение

Метод возвращает `true`, если исходная строка начиналась со знака `+`, а метод [Parser::parse](../parser/parse.md) определил страну по коду и проверил номер по правилам нумерации страны. Если разбор остановился раньше или знака `+` не было, метод возвращает `false`.

Признак может быть `true` и у невалидного номера. Сначала проверьте номер методом [isValid](is-valid.md).

## Примеры

**Пример.** Код проверяет номер со знаком `+` и без него:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$parser = Parser::getInstance();

foreach (['+44 20 0000 0000', '442000000000'] as $rawNumber)
{
    $number = $parser->parse($rawNumber, 'GB');
    echo $rawNumber . ': ' . var_export($number->hasPlus(), true) . PHP_EOL;
}
```

Код выведет:

```text
+44 20 0000 0000: true
442000000000: false
```

## Смотрите также

- [PhoneNumber::isInternational](is-international.md)
- [PhoneNumber::setHasPlus](set-has-plus.md)
