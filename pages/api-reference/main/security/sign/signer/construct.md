---
title: Создать объект подписи Signer::__construct
description: Конструктор Signer создает объект подписи с алгоритмом HMAC sha256 или с переданным алгоритмом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Signer::__construct` создает объект подписи. Без аргумента конструктор берет алгоритм HMAC с хеш-функцией `sha256` — объект `Bitrix\Main\Security\Sign\HmacAlgorithm`.

Сигнатура метода в классе `Bitrix\Main\Security\Sign\Signer`:

```php
public function __construct(?SigningAlgorithm $algorithm = null)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| algorithm | [`Bitrix\Main\Security\Sign\SigningAlgorithm`](../signing-algorithm/index.md) или `null` | Задает алгоритм подписи. По умолчанию — `null`, тогда конструктор создает `new HmacAlgorithm()` |

## Особенности

- Класс [SigningAlgorithm](../signing-algorithm/index.md) абстрактный. Свой алгоритм наследует его и переопределяет метод `getSignature($value, $key)`, иначе `getSignature` выбрасывает `Bitrix\Main\NotImplementedException`. Метод `verify` в `SigningAlgorithm` сравнивает подписи оператором `===`.
- Объект `Signer` переводит подпись от алгоритма в шестнадцатеричную строку функцией `bin2hex`.
- Хеш-функцию HMAC задает конструктор [HmacAlgorithm](../hmac-algorithm/construct.md), например `new HmacAlgorithm('sha1')`. Имя должно входить в список функции PHP `hash_algos()`, иначе `HmacAlgorithm` выбрасывает `Bitrix\Main\ArgumentOutOfRangeException`.
- Конструктор не задает ключ. Пока ключ не задан методом [setKey](set-key.md), объект подписывает ключом по умолчанию.

## Примеры

**Пример.** Код подписывает строку алгоритмом HMAC с хеш-функцией `sha1`:

```php
<?php
use Bitrix\Main\Security\Sign\HmacAlgorithm;
use Bitrix\Main\Security\Sign\Signer;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$signer = new Signer(new HmacAlgorithm('sha1'));
$signer->setKey('demo-key');

echo $signer->sign('kg');
```

Код выведет `kg.124f61a936a10435ce7370c14898353901460767`.

## Смотрите также

- [Signer::setKey](set-key.md)
- [Signer::sign](sign.md)
