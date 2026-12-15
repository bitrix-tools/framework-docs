---
title: Получить подпись строки и срока действия TimeSigner::getSignature
description: Метод TimeSigner::getSignature возвращает подпись строки и срока действия шестнадцатеричной строкой без самих значений.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `TimeSigner::getSignature` возвращает подпись строки и срока действия без самих значений. Метод нужен, если строку, срок и подпись передают раздельно, например в трех параметрах ссылки. Чтобы проверить такую подпись, вызовите [validate](validate.md).

Сигнатура метода в классе `Bitrix\Main\Security\Sign\TimeSigner`:

```php
public function getSignature($value, $timestamp, $salt = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Задает строку, которую нужно подписать |
| timestamp\* | `int` | Задает срок действия — метку времени Unix |
| salt | `string` или `null` | Задает соль — от трех до пятидесяти символов `a-z`, `A-Z`, `0-9`, `_`, `.`, `-`. По умолчанию — `null`, подпись без соли |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает подпись — шестнадцатеричную строку в нижнем регистре. С алгоритмом по умолчанию HMAC `sha256` длина подписи — 64 символа.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentTypeException` | Значение `value` не строка |
| `Bitrix\Main\Security\Sign\BadSignatureException` | Соль не подходит под формат, в том числе пустая строка. Сообщение — `Malformed salt, only [a-zA-Z0-9_.-]{3,50} characters are acceptable` |

## Особенности

- В отличие от [sign](sign.md), метод не разбирает описание времени вида `'+1 hour'`. Передавайте метку времени, иначе проверка подписи не пройдет.
- Метод не проверяет срок и подписывает строку, даже если срок уже истек. Методы [validate](validate.md) и [unsign](unsign.md) отклонят такую подпись.

## Примеры

**Пример.** Код получает подпись строки со сроком в один час и проверяет ее методом `validate`:

```php
<?php
use Bitrix\Main\Security\Sign\TimeSigner;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$signer = new TimeSigner();
$expires = time() + 3600;
$signature = $signer->getSignature('kg', $expires, 'unit_link');

echo mb_strlen($signature) . PHP_EOL;
var_dump($signer->validate('kg', $expires, $signature, 'unit_link'));
```

Код выведет:

```text
64
bool(true)
```

## Смотрите также

- [TimeSigner::validate](validate.md)
- [TimeSigner::sign](sign.md)
- [Signer::getSignature](../signer/get-signature.md)
