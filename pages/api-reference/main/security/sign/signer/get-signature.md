---
title: Получить подпись строки Signer::getSignature
description: Метод Signer::getSignature возвращает подпись строки шестнадцатеричной строкой без самой строки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Signer::getSignature` возвращает подпись строки без самой строки. Метод нужен, если строку и подпись передают раздельно, например в двух полях формы. Чтобы проверить такую подпись, вызовите [validate](validate.md).

Сигнатура метода в классе `Bitrix\Main\Security\Sign\Signer`:

```php
public function getSignature($value, $salt = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Задает строку, которую нужно подписать |
| salt | `string` или `null` | Задает соль — от трех до пятидесяти символов `a-z`, `A-Z`, `0-9`, `_`, `.`, `-`. По умолчанию — `null`, подпись без соли |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает подпись — шестнадцатеричную строку в нижнем регистре. С алгоритмом по умолчанию HMAC `sha256` длина подписи — 64 символа.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentTypeException` | Значение `value` не строка |
| `Bitrix\Main\Security\Sign\BadSignatureException` | Соль не подходит под формат, в том числе пустая строка. Сообщение — `Malformed salt, only [a-zA-Z0-9_.-]{3,50} characters are acceptable` |

## Примеры

**Пример.** Код получает подпись строки с солью и проверяет ее методом `validate`:

```php
<?php
use Bitrix\Main\Security\Sign\Signer;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$signer = new Signer();
$signature = $signer->getSignature('kg', 'unit_form');

echo mb_strlen($signature) . PHP_EOL;
var_dump($signer->validate('kg', $signature, 'unit_form'));
```

Код выведет:

```text
64
bool(true)
```

## Смотрите также

- [Signer::validate](validate.md)
- [Signer::sign](sign.md)
