---
title: Создать объект шифра Cipher::__construct
description: Конструктор Cipher создает объект симметричного шифра и проверяет, что выбранные алгоритмы поддерживает OpenSSL.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Cipher::__construct` создает объект шифра и проверяет, что выбранные алгоритмы поддерживает OpenSSL. Без аргументов класс работает с алгоритмами `aes-256-ctr` и `sha256` и с включенным контролем целостности.

Сигнатура метода в классе `Bitrix\Main\Security\Cipher`:

```php
public function __construct($cipherAlgorithm = 'aes-256-ctr', $hashAlgorithm = 'sha256', $calculateHash = true)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| cipherAlgorithm | `string` | Задает алгоритм шифрования. По умолчанию — `aes-256-ctr` |
| hashAlgorithm | `string` | Задает алгоритм хеширования для контроля целостности. По умолчанию — `sha256` |
| calculateHash | `bool` | Включает контроль целостности данных. По умолчанию — `true` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\Security\SecurityException` | В PHP нет расширения OpenSSL |
| `\Bitrix\Main\Security\SecurityException` | Алгоритма шифрования нет в списке `openssl_get_cipher_methods(true)` |
| `\Bitrix\Main\Security\SecurityException` | Алгоритма хеширования нет в списке `openssl_get_md_methods(true)` |

## Особенности

Длину вектора инициализации конструктор вычисляет один раз функцией `openssl_cipher_iv_length` и сохраняет в свойстве объекта. Методы `encrypt` и `decrypt` берут ее оттуда, поэтому менять алгоритм шифра после создания объекта нельзя.

Аргумент `calculateHash` приводится к типу `bool`. Значение `0`, `''` и `null` выключают контроль целостности, остальные значения его включают.

## Примеры

**Пример.** Код создает шифр с алгоритмами по умолчанию, шифрует строку и выводит длину результата в кодировке `base64`:

```php
<?php
use Bitrix\Main\Security\Cipher;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cipher = new Cipher();
$encrypted = $cipher->encrypt('demo_data', 'demo_key');

echo strlen(base64_encode($encrypted));
```

Код выведет `76`.

**Пример.** Код создает шифр с другими алгоритмами и проверяет, что данные расшифровываются:

```php
<?php
use Bitrix\Main\Security\Cipher;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cipher = new Cipher('aes-128-cbc', 'sha1');
$encrypted = $cipher->encrypt('demo_data', 'demo_key');

echo $cipher->decrypt($encrypted, 'demo_key');
```

Код выведет `demo_data`.

**Пример.** Код проверяет обработку неизвестного алгоритма шифрования:

```php
<?php
use Bitrix\Main\Security\Cipher;
use Bitrix\Main\Security\SecurityException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

try
{
    $cipher = new Cipher('demo-cipher');
}
catch (SecurityException $e)
{
    echo $e->getMessage();
}
```

Код выведет `Unknown cipher algorithm demo-cipher.`.

## Смотрите также

- [Зашифровать данные](encrypt.md)
- [Расшифровать данные](decrypt.md)
- [Шифрование данных](../../../../security/cipher.md)
