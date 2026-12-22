---
title: CookiesCrypter — шифрование cookie
description: Класс Bitrix\Main\Web\CookiesCrypter шифрует и расшифровывает значения cookie CryptoCookie. Ядро вызывает его при отправке ответа и при чтении запроса.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `CookiesCrypter` шифрует и расшифровывает значения cookie [CryptoCookie](../crypto-cookie/index.md). Сам объект `CryptoCookie` значение не шифрует: это делает `CookiesCrypter`.

В прикладном коде класс напрямую нужен редко. Ядро создает его само: `HttpResponse` вызывает `shouldEncrypt` и `encrypt` при отправке cookie, а `HttpRequest` вызывает `shouldDecrypt` и `decrypt` при чтении запроса. Обращайтесь к классу, если нужно расшифровать cookie вне запроса или проверить, зашифровано ли значение.

Класс `final`: наследовать его нельзя.

Ключ шифрования ядро берет из секции `crypto` конфигурации ядра, файл `/bitrix/.settings.php`. Без ключа методы шифрования завершаются исключением `SystemException`. Как устроены защищенные cookie, описано в статье [Защищенные cookie](../../../../security/secure-cookies.md).

{% note warning "" %}

Ключ шифрования не выводите и не записывайте в журнал. По нему расшифровываются cookie сайта.

{% endnote %}

## Константы

| Константа | Значение | Описание |
| --- | --- | --- |
| `COOKIE_MAX_SIZE` | `4096` | Предельный размер одной cookie в байтах |
| `COOKIE_RESERVED_SUFFIX_BYTES` | `3` | Запас байтов на суффикс имени части, например `_0` |

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект шифрования | |
| [encrypt](encrypt.md) | Шифрует cookie и делит значение на части | |
| [decrypt](decrypt.md) | Расшифровывает значение cookie | |
| [shouldEncrypt](should-encrypt.md) | Проверяет, нужно ли шифровать cookie | |
| [shouldDecrypt](should-decrypt.md) | Проверяет, нужно ли расшифровывать значение | |
| [getCipherKey](get-cipher-key.md) | Возвращает ключ шифрования | |

## Смотрите также

- [Защищенные cookie](../../../../security/secure-cookies.md)
- [CryptoCookie](../crypto-cookie/index.md)
- [Cookie-файлы](../../../../framework/cookies.md)
