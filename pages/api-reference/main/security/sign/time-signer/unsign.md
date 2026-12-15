---
title: Проверить подпись со сроком и получить строку TimeSigner::unsign
description: Метод TimeSigner::unsign проверяет подпись и срок действия, возвращает исходную строку или выбрасывает BadSignatureException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `TimeSigner::unsign` проверяет подпись и срок действия значения, которое вернул [sign](sign.md), и возвращает исходную строку без срока и подписи. Если подпись не совпала или срок истек, метод выбрасывает исключение.

Сигнатура метода в классе `Bitrix\Main\Security\Sign\TimeSigner`:

```php
public function unsign($signedValue, $salt = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| signedValue\* | `string` | Задает подписанную строку вида `{строка}{разделитель}{срок}{разделитель}{подпись}` |
| salt | `string` или `null` | Задает соль, с которой строку подписали. По умолчанию — `null`, подпись без соли |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает исходную строку — часть до срока действия.

## Исключения

#|
|| Исключение | Когда возникает ||
|| `Bitrix\Main\ArgumentTypeException` | Значение `signedValue` не строка ||
|| `Bitrix\Main\Security\Sign\BadSignatureException` | Значение не прошло проверку. Сообщение исключения указывает причину:

- `Separator not found in value` — значение — некорректный UTF-8, в нем нет разделителя или перед верной подписью нет срока действия,
- `Malformed salt, only [a-zA-Z0-9_.-]{3,50} characters are acceptable` — соль не подходит под формат, в том числе пустая строка,
- `Signature must be hexadecimal string` — часть после последнего разделителя содержит символы, кроме `0-9`, `a-f`, `A-F`,
- `Signature does not match` — подпись не совпала, потому что изменили строку, срок или подпись, передали другую соль или объект использует другой ключ,
- `Malformed timestamp …` — подпись совпала, но на месте срока стоит ноль, отрицательное число или строка, которая не начинается с числа,
- `Signature timestamp expired (… < …)` — подпись совпала, но срок действия истек. В скобках — срок и текущее время.

||
|#

## Особенности

- Сначала метод проверяет подпись, потом срок. Сообщение об истекшем сроке означает, что подпись верна.
- Срок включает последнюю секунду. Подпись перестает действовать, когда текущее время становится больше метки времени.
- Для всех причин отказа метод выбрасывает одно исключение — `BadSignatureException` с кодом `140`. Отличить истекший срок от подмены можно только по тексту сообщения.
- Метод не запоминает проверенные значения. До конца срока одно и то же значение проходит проверку сколько угодно раз.

## Примеры

**Пример.** Код проверяет подписанное значение, а потом продлевает в нем срок на час без новой подписи:

```php
<?php
use Bitrix\Main\Security\Sign\BadSignatureException;
use Bitrix\Main\Security\Sign\TimeSigner;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$signer = new TimeSigner();
$signed = $signer->sign('kg', '+1 hour', 'unit_link');

echo $signer->unsign($signed, 'unit_link') . PHP_EOL;

[$value, $expires, $signature] = $signer->unpack($signed, 3);
$changed = $signer->pack([$value, (int)$expires + 3600, $signature]);

try
{
    $signer->unsign($changed, 'unit_link');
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

- [TimeSigner::sign](sign.md)
- [TimeSigner::validate](validate.md)
- [Signer::unsign](../signer/unsign.md)
