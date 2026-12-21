---
title: Создать алгоритм HMAC HmacAlgorithm::__construct
description: Конструктор HmacAlgorithm создает алгоритм подписи HMAC с хеш-функцией sha256 или с переданной хеш-функцией.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 16.0.0

{% endnote %}

Конструктор `HmacAlgorithm::__construct` создает алгоритм подписи HMAC. Без аргумента или с пустым значением алгоритм остается на хеш-функции `sha256`. Переданное имя конструктор передает в [setHashAlgorithm](set-hash-algorithm.md).

Сигнатура метода в классе `Bitrix\Main\Security\Sign\HmacAlgorithm`:

```php
public function __construct($hashAlgorithm = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| hashAlgorithm | `string` или `null` | Задает хеш-функцию HMAC, например `sha256` или `sha512`. По умолчанию — `null`, тогда остается `sha256` |

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentOutOfRangeException` | Имя хеш-функции не входит в список функции PHP `hash_algos()`. Исключение приходит из [setHashAlgorithm](set-hash-algorithm.md) |

## Особенности

- Пустая строка считается пустым значением: проверка `if ($hashAlgorithm)` не пропускает ее в [setHashAlgorithm](set-hash-algorithm.md), и алгоритм остается на `sha256`.
- Конструктор не задает ключ: ключ передают в каждый вызов [getSignature](get-signature.md) или задают у `Signer` методом [Signer::setKey](../signer/set-key.md).

## Примеры

**Пример.** Алгоритм с хеш-функцией `sha512` и его хеш-функция по умолчанию:

```php
<?php
use Bitrix\Main\Security\Sign\HmacAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$default = new HmacAlgorithm();
$sha512 = new HmacAlgorithm('sha512');

echo $default->getHashAlgorithm() . PHP_EOL;
echo $sha512->getHashAlgorithm() . PHP_EOL;
echo bin2hex($sha512->getSignature('demo_value', 'demo_key'));
```

Код выведет:

```text
sha256
sha512
5637c5c289ab3e55910a8d27e6ec50d49a3c79596bd98bc09928724091d123e9c04c2636eb67b28f5e7f4ea59f7f838f81ce622bcce53ccbe0b8d853a48bfbe8
```

## Смотрите также

- [HmacAlgorithm::setHashAlgorithm](set-hash-algorithm.md)
- [Signer::__construct](../signer/construct.md)
