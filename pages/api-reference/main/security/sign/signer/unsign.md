---
title: Проверить подпись и получить строку Signer::unsign
description: Метод Signer::unsign проверяет подпись подписанной строки и возвращает исходную строку или выбрасывает BadSignatureException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Signer::unsign` проверяет подпись строки, которую вернул [sign](sign.md), и возвращает исходную строку без подписи. Если подпись не прошла проверку, метод выбрасывает исключение.

Сигнатура метода в классе `Bitrix\Main\Security\Sign\Signer`:

```php
public function unsign($signedValue, $salt = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| signedValue\* | `string` | Задает подписанную строку вида `{строка}{разделитель}{подпись}` |
| salt | `string` или `null` | Задает соль, с которой строку подписали. По умолчанию — `null`, подпись без соли |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает исходную строку — часть до последнего разделителя.

## Исключения

#|
|| Исключение | Когда возникает ||
|| `Bitrix\Main\ArgumentTypeException` | Значение `signedValue` не строка ||
|| `Bitrix\Main\Security\Sign\BadSignatureException` | Подпись не прошла проверку. Сообщение исключения указывает причину:

- `Separator not found in value` — в строке нет разделителя,
- `Malformed salt, only [a-zA-Z0-9_.-]{3,50} characters are acceptable` — соль не подходит под формат, в том числе пустая строка,
- `Signature must be hexadecimal string` — часть после разделителя содержит символы, кроме `0-9`, `a-f`, `A-F`,
- `Signature does not match` — подпись не совпала, потому что изменили строку или подпись, передали другую соль или объект использует другой ключ.

||
|#

## Особенности

Метод проверяет причины в порядке из таблицы исключений. Например, для строки без разделителя метод сообщит `Separator not found in value`, даже если соль тоже неверная.

## Примеры

**Пример.** Код проверяет подписанную строку с правильной и неправильной солью:

```php
<?php
use Bitrix\Main\Security\Sign\BadSignatureException;
use Bitrix\Main\Security\Sign\Signer;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$signer =
    (new Signer())
        ->setKey('demo-key')
;

$signed = $signer->sign('kg', 'unit_salt');

echo $signer->unsign($signed, 'unit_salt') . PHP_EOL;

try
{
    $signer->unsign($signed, 'other_salt');
}
catch (BadSignatureException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет:

```text
kg
Signature does not match
```

## Смотрите также

- [Signer::sign](sign.md)
- [Signer::validate](validate.md)
- [Signer::unpack](unpack.md)
