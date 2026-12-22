---
title: Получить ключ шифрования CookiesCrypter::getCipherKey
description: Метод CookiesCrypter::getCipherKey возвращает ключ шифрования cookie. До первого шифрования обращение к методу завершается ошибкой.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CookiesCrypter::getCipherKey` возвращает ключ, которым класс шифрует и расшифровывает cookie.

Сигнатура метода в классе `Bitrix\Main\Web\CookiesCrypter`:

```php
public function getCipherKey(): string
```

## Возвращаемое значение

Метод возвращает строку ключа. Ключ состоит из значения `crypto_key` секции `crypto` конфигурации ядра и суффикса `cookiecrypter`.

## Особенности

- Ключ класс готовит при первом шифровании в [encrypt](encrypt.md) или первой расшифровке в [decrypt](decrypt.md). Вызов `decrypt` для обычного значения ключ не готовит. Если вызвать `getCipherKey` раньше, свойство еще не задано, и PHP выбрасывает ошибку `Typed property Bitrix\Main\Web\CookiesCrypter::$cipherKey must not be accessed before initialization`.
- Метод возвращает ключ, а не cookie. Значение ключа не выводите и не записывайте в журнал: по нему расшифровываются cookie сайта.
- Метод не проверяет ключ и не создает его, если в конфигурации ключа нет. Исключение про отсутствующий ключ выбрасывает первое шифрование или расшифровка. После него `getCipherKey` и повторные вызовы у того же объекта завершаются ошибкой `TypeError`.

## Примеры

**Пример.** Код показывает ошибку до шифрования и проверяет суффикс ключа после:

```php
<?php
use Bitrix\Main\Web\CookiesCrypter;
use Bitrix\Main\Web\CryptoCookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$crypter = new CookiesCrypter();

try
{
    $crypter->getCipherKey();
}
catch (\Error $e)
{
    echo $e->getMessage() . PHP_EOL;
}

$crypter->encrypt(new CryptoCookie('demo_secret', 'Заказ №42'));
$key = $crypter->getCipherKey();

var_dump(str_ends_with($key, 'cookiecrypter'));
```

Код выведет:

```text
Typed property Bitrix\Main\Web\CookiesCrypter::$cipherKey must not be accessed before initialization
bool(true)
```

## Смотрите также

- [CookiesCrypter::encrypt](encrypt.md)
- [Защищенные cookie](../../../../security/secure-cookies.md)
