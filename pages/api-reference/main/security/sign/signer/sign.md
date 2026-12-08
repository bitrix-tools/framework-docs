---
title: Подписать строку Signer::sign
description: Метод Signer::sign подписывает строку и возвращает ее вместе с подписью в формате строка, разделитель, подпись.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Signer::sign` подписывает строку и возвращает ее вместе с подписью. Метод [unsign](unsign.md) проверяет такую строку и возвращает исходное значение.

Сигнатура метода в классе `Bitrix\Main\Security\Sign\Signer`:

```php
public function sign($value, $salt = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Задает строку, которую нужно подписать. Массив или объект сначала переведите в строку, например методом [Json::encode](../../../web/json/encode.md) |
| salt | `string` или `null` | Задает соль — от трех до пятидесяти символов `a-z`, `A-Z`, `0-9`, `_`, `.`, `-`. Разная соль дает разные подписи для одной строки. По умолчанию — `null`, подпись без соли |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает строку вида `{строка}{разделитель}{подпись}`, например `kg.7ded0172…`. Разделитель по умолчанию — точка. Подпись — шестнадцатеричная строка из [getSignature](get-signature.md).

Строка остается в подписанном значении как есть, без шифрования.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentTypeException` | Значение `value` не строка |
| `Bitrix\Main\Security\Sign\BadSignatureException` | Соль не подходит под формат, в том числе пустая строка. Сообщение — `Malformed salt, only [a-zA-Z0-9_.-]{3,50} characters are acceptable` |

## Особенности

Строка может содержать разделитель. Метод [unsign](unsign.md) ищет последний разделитель, поэтому строка `1.5 kg` с точкой проверяется без ошибок.

## Примеры

**Пример.** Код подписывает строку с солью своим ключом:

```php
<?php
use Bitrix\Main\Security\Sign\Signer;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$signer =
    (new Signer())
        ->setKey('demo-key')
;

echo $signer->sign('kg', 'unit_salt');
```

Код выведет `kg.aa0928ab1748455ac7752211d96ef9e5715f9da93d86c2cca15ce1f156e41725`.

## Смотрите также

- [Signer::unsign](unsign.md)
- [Signer::getSignature](get-signature.md)
- [Signer::setKey](set-key.md)
