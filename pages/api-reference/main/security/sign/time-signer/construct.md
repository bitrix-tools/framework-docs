---
title: Создать объект подписи со сроком действия TimeSigner::__construct
description: Конструктор TimeSigner создает объект подписи со сроком действия. Алгоритм подписи — HMAC sha256 или тот, который передали в конструктор.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `TimeSigner::__construct` создает объект подписи со сроком действия. Конструктор создает внутри `TimeSigner` объект [Signer](../signer/index.md) и передает ему алгоритм. Без аргумента `Signer` берет алгоритм HMAC с хеш-функцией `sha256` — объект `Bitrix\Main\Security\Sign\HmacAlgorithm`.

Сигнатура метода в классе `Bitrix\Main\Security\Sign\TimeSigner`:

```php
public function __construct(?SigningAlgorithm $algorithm = null)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| algorithm | [`Bitrix\Main\Security\Sign\SigningAlgorithm`](../signing-algorithm/index.md) или `null` | Задает алгоритм подписи. По умолчанию — `null`, тогда `Signer` создает `new HmacAlgorithm()` |

## Особенности

- Требования к своему алгоритму те же, что у класса `Signer`. Они описаны на странице [Signer::__construct](../signer/construct.md).
- Конструктор не задает ключ. Пока ключ не задан методом [setKey](set-key.md), объект подписывает ключом по умолчанию.

## Примеры

**Пример.** Код подписывает строку на час алгоритмом HMAC с хеш-функцией `sha1` и выводит длину подписи и исходную строку:

```php
<?php
use Bitrix\Main\Security\Sign\HmacAlgorithm;
use Bitrix\Main\Security\Sign\TimeSigner;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$signer = new TimeSigner(new HmacAlgorithm('sha1'));

$signed = $signer->sign('kg', '+1 hour');
[, $signature] = $signer->unpack($signed);

echo mb_strlen($signature) . PHP_EOL;
echo $signer->unsign($signed);
```

Код выведет:

```text
40
kg
```

## Смотрите также

- [TimeSigner::setKey](set-key.md)
- [TimeSigner::sign](sign.md)
- [Signer::__construct](../signer/construct.md)
