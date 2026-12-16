---
title: Получить национальный префикс PhoneNumber::getNationalPrefix
description: Метод PhoneNumber::getNationalPrefix возвращает национальный префикс из исходной строки, например 0 для номера 020 0000 0000.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::getNationalPrefix` возвращает национальный префикс — цифры, которые набирают перед номером при звонке внутри страны, например `0` в номере `020 0000 0000`.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function getNationalPrefix()
```

## Возвращаемое значение

Для валидного номера метод возвращает префикс, который метод [Parser::parse](../parser/parse.md) отрезал от исходной строки. Если в строке префикса не было, например номер записан в международном формате, метод возвращает пустую строку.

Для невалидного номера метод возвращает `null`.

## Примеры

**Пример.** Код выводит префикс для номера в национальном и в международном формате:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$parser = Parser::getInstance();

foreach (['020 0000 0000', '+44 20 0000 0000'] as $rawNumber)
{
    echo $rawNumber . ': "' . $parser->parse($rawNumber, 'GB')->getNationalPrefix() . '"' . PHP_EOL;
}
```

Код выведет:

```text
020 0000 0000: "0"
+44 20 0000 0000: ""
```

## Смотрите также

- [PhoneNumber::getNationalNumber](get-national-number.md)
- [PhoneNumber::setNationalPrefix](set-national-prefix.md)
