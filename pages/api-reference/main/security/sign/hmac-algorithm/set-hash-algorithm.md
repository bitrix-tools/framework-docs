---
title: Задать хеш-функцию HMAC HmacAlgorithm::setHashAlgorithm
description: Метод HmacAlgorithm::setHashAlgorithm задает хеш-функцию для HMAC и проверяет имя по списку hash_algos.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HmacAlgorithm::setHashAlgorithm` задает хеш-функцию, которой алгоритм считает подпись. Имя проверяется по списку функции PHP `hash_algos()`.

Сигнатура метода в классе `Bitrix\Main\Security\Sign\HmacAlgorithm`:

```php
public function setHashAlgorithm($hashAlgorithm)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| hashAlgorithm\* | `string` | Задает имя хеш-функции из списка `hash_algos()`, например `sha256` или `sha512` |

## Возвращаемое значение

Метод возвращает объект алгоритма, поэтому вызов можно продолжать цепочкой, например `$algorithm->setHashAlgorithm('sha512')->getSignature(...)`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentOutOfRangeException` | Имя хеш-функции не входит в список `hash_algos()`. Первый аргумент исключения — `hashAlgorithm`, второй — список допустимых имен |

## Особенности

- Метод меняет хеш-функцию у объекта: следующие вызовы [getSignature](get-signature.md) считают подпись уже ей.
- Смена хеш-функции меняет и подпись: подписи, посчитанные до и после смены, не совпадут.

## Примеры

**Пример.** Код меняет хеш-функцию у готового алгоритма и ловит недопустимое имя:

```php
<?php
use Bitrix\Main\ArgumentOutOfRangeException;
use Bitrix\Main\Security\Sign\HmacAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$algorithm = new HmacAlgorithm();
echo $algorithm->getHashAlgorithm() . PHP_EOL;

$algorithm->setHashAlgorithm('sha512');
echo $algorithm->getHashAlgorithm() . PHP_EOL;

try
{
    $algorithm->setHashAlgorithm('demo-hash');
}
catch (ArgumentOutOfRangeException $exception)
{
    echo $exception->getParameter();
}
```

Код выведет:

```text
sha256
sha512
hashAlgorithm
```

## Смотрите также

- [HmacAlgorithm::getHashAlgorithm](get-hash-algorithm.md)
- [HmacAlgorithm::getSignature](get-signature.md)
