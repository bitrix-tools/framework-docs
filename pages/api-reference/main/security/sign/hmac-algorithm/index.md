---
title: HmacAlgorithm — алгоритм подписи HMAC
description: Класс Bitrix\Main\Security\Sign\HmacAlgorithm считает подпись строки по схеме HMAC и проверяет ее за постоянное время. Signer берет этот алгоритм по умолчанию.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Security\Sign`

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 14.0.7

{% endnote %}

## Когда использовать

Класс `HmacAlgorithm` считает подпись строки по схеме HMAC и проверяет ее. Это алгоритм по умолчанию у [Signer](../signer/index.md) и [TimeSigner](../time-signer/index.md).

Свой объект алгоритма передают в [конструктор Signer](../signer/construct.md), когда нужна другая хеш-функция, например `sha512`. Для этого достаточно создать `HmacAlgorithm` с именем хеш-функции: [конструктор](construct.md) вызывает [setHashAlgorithm](set-hash-algorithm.md).

Если нужна не HMAC, а другая схема подписи, наследуйте базовый класс [SigningAlgorithm](../signing-algorithm/index.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает алгоритм HMAC с заданной хеш-функцией | 16.0.0 |
| [setHashAlgorithm](set-hash-algorithm.md) | Задает хеш-функцию для HMAC | |
| [getHashAlgorithm](get-hash-algorithm.md) | Возвращает текущую хеш-функцию | |
| [getSignature](get-signature.md) | Возвращает двоичную подпись строки | |
| [verify](verify.md) | Проверяет подпись за постоянное время | |

## Наследование {#inheritance}

Класс наследует [SigningAlgorithm](../signing-algorithm/index.md) и переопределяет его методы `getSignature` и `verify`. Метод `compareStrings`, который сравнивает подписи, защищенный: снаружи его не вызывают, поведение описано на странице [verify](verify.md).

## Особенности

- Хеш-функция по умолчанию — `sha256`.
- Подпись — двоичная строка, а не шестнадцатеричная. `Signer` переводит ее в шестнадцатеричный вид функцией `bin2hex`.
- Проверка подписи сравнивает строки за постоянное время.

**Пример.** Подписи одной строки с разными хеш-функциями:

```php
<?php
use Bitrix\Main\Security\Sign\HmacAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$sha256 = new HmacAlgorithm();
$sha512 = new HmacAlgorithm('sha512');

echo bin2hex($sha256->getSignature('demo_value', 'demo_key')) . PHP_EOL;
echo bin2hex($sha512->getSignature('demo_value', 'demo_key')) . PHP_EOL;
```

Код выведет:

```text
9074e686f4d8ba37514cf9c6bdc792eae7bae2820c34480caf321d091aa262d9
5637c5c289ab3e55910a8d27e6ec50d49a3c79596bd98bc09928724091d123e9c04c2636eb67b28f5e7f4ea59f7f838f81ce622bcce53ccbe0b8d853a48bfbe8
```

## Смотрите также

- [Signer](../signer/index.md)
- [SigningAlgorithm](../signing-algorithm/index.md)
