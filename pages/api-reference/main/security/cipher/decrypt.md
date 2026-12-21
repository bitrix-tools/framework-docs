---
title: Расшифровать данные Cipher::decrypt
description: Метод Cipher::decrypt расшифровывает данные, полученные методом encrypt, и проверяет их хеш при включенном контроле целостности.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cipher::decrypt` расшифровывает двоичные данные и возвращает исходную строку. При включенном контроле целостности метод проверяет хеш данных и выбрасывает исключение, если данные повреждены или передан другой ключ.

Сигнатура метода в классе `Bitrix\Main\Security\Cipher`:

```php
public function decrypt($data, $key)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `string` | Задает двоичные данные, полученные методом `encrypt` |
| key\* | `string` | Задает ключ шифрования. Должен совпадать с ключом, которым данные шифровали |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает расшифрованную строку `string`. При включенном контроле целостности из результата вычитается хеш, поэтому возвращается только исходная строка.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\Security\SecurityException` | Функция `openssl_decrypt` вернула `false`: алгоритм шифра не подходит к данным или они короче вектора инициализации |
| `\Bitrix\Main\Security\SecurityException` | При включенном контроле целостности хеш расшифрованных данных не совпал с сохраненным: передан другой ключ или данные повреждены |

## Особенности

Первые `ivLength` байт данных метод считает вектором инициализации, остальное — зашифрованными данными. Поэтому расшифровывать нужно весь результат `encrypt` целиком, а не закодированные в `base64` обрывки.

Без контроля целостности неверный ключ не обнаруживается. Потоковый шифр вроде `aes-256-ctr` возвращает строку той же длины даже с другим ключом, и метод возвращает мусор без исключения. Включайте контроль целостности, если данные приходят из ненадежного источника.

## Примеры

**Пример.** Код шифрует строку и расшифровывает ее тем же ключом:

```php
<?php
use Bitrix\Main\Security\Cipher;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cipher = new Cipher();
$encrypted = $cipher->encrypt('demo_data', 'demo_key');

echo $cipher->decrypt($encrypted, 'demo_key');
```

Код выведет `demo_data`.

**Пример.** Код пытается расшифровать данные другим ключом и перехватывает исключение:

```php
<?php
use Bitrix\Main\Security\Cipher;
use Bitrix\Main\Security\SecurityException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cipher = new Cipher();
$encrypted = $cipher->encrypt('demo_data', 'demo_key');

try
{
    echo $cipher->decrypt($encrypted, 'other_key');
}
catch (SecurityException $e)
{
    echo $e->getMessage();
}
```

Код выведет `The hash is incorrect: the data was corrupted or a wrong key was supplied.`.

**Пример.** Код шифрует и расшифровывает данные с выключенным контролем целостности и сравнивает результат с исходной строкой:

```php
<?php
use Bitrix\Main\Security\Cipher;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cipher = new Cipher('aes-256-ctr', 'sha256', false);
$encrypted = $cipher->encrypt('demo_data', 'demo_key');
$decrypted = $cipher->decrypt($encrypted, 'other_key');

var_dump($decrypted === 'demo_data');
```

Код выведет `bool(false)`.

## Смотрите также

- [Зашифровать данные](encrypt.md)
- [Создать объект шифра](construct.md)
- [Шифрование данных](../../../../security/cipher.md)
