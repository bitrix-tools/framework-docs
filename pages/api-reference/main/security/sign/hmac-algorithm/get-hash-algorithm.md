---
title: Получить хеш-функцию HMAC HmacAlgorithm::getHashAlgorithm
description: Метод HmacAlgorithm::getHashAlgorithm возвращает имя хеш-функции, которой алгоритм считает подпись. По умолчанию это sha256.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HmacAlgorithm::getHashAlgorithm` возвращает имя хеш-функции, которой алгоритм считает подпись.

Сигнатура метода в классе `Bitrix\Main\Security\Sign\HmacAlgorithm`:

```php
public function getHashAlgorithm()
```

## Возвращаемое значение

Метод возвращает имя хеш-функции строкой. По умолчанию — `sha256`, другое имя задает [setHashAlgorithm](set-hash-algorithm.md) или [конструктор](construct.md).

## Примеры

**Пример.** Код выводит хеш-функцию по умолчанию и после смены:

```php
<?php
use Bitrix\Main\Security\Sign\HmacAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$algorithm = new HmacAlgorithm();
echo $algorithm->getHashAlgorithm() . PHP_EOL;

echo $algorithm->setHashAlgorithm('sha512')->getHashAlgorithm();
```

Код выведет:

```text
sha256
sha512
```

## Смотрите также

- [HmacAlgorithm::setHashAlgorithm](set-hash-algorithm.md)
