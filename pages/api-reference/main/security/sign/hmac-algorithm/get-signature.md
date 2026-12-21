---
title: Получить подпись строки HmacAlgorithm::getSignature
description: Метод HmacAlgorithm::getSignature возвращает двоичную подпись строки по схеме HMAC с выбранной хеш-функцией.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HmacAlgorithm::getSignature` возвращает подпись строки по схеме HMAC. Хеш-функцию задает [конструктор](construct.md) или [setHashAlgorithm](set-hash-algorithm.md).

Сигнатура метода в классе `Bitrix\Main\Security\Sign\HmacAlgorithm`:

```php
public function getSignature($value, $key)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Задает строку, которую нужно подписать |
| key\* | `string` | Задает секретный ключ HMAC |

## Возвращаемое значение

Метод возвращает подпись двоичной строкой: для `sha256` это 32 байта, для `sha512` — 64 байта. Шестнадцатеричную строку метод не возвращает.

## Особенности

- Метод возвращает двоичную строку, поэтому печатать подпись без кодирования нельзя: в вывод попадут непечатаемые байты. Для показа используйте `bin2hex`.
- [Signer::getSignature](../signer/get-signature.md) кодирует результат этого метода функцией `bin2hex`, поэтому в подписанном значении подпись шестнадцатеричная.
- HMAC детерминирован: при одном ключе, одной строке и одной хеш-функции подпись всегда одинаковая.
- Метод вызывается из [verify](verify.md) при проверке подписи.

## Примеры

**Пример.** Код печатает подпись в шестнадцатеричном виде и ее длину в байтах:

```php
<?php
use Bitrix\Main\Security\Sign\HmacAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$algorithm = new HmacAlgorithm();
$signature = $algorithm->getSignature('demo_value', 'demo_key');

echo bin2hex($signature) . PHP_EOL;
echo strlen($signature);
```

Код выведет:

```text
9074e686f4d8ba37514cf9c6bdc792eae7bae2820c34480caf321d091aa262d9
32
```

## Смотрите также

- [HmacAlgorithm::verify](verify.md)
- [Signer::getSignature](../signer/get-signature.md)
