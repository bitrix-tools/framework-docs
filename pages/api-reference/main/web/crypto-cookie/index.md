---
title: CryptoCookie — cookie с шифрованным значением
description: Класс Bitrix\Main\Web\CryptoCookie описывает cookie, значение которой ядро шифрует при отправке и расшифровывает при чтении. Наследник Cookie.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `CryptoCookie` нужен, чтобы хранить в cookie данные, которые не должны быть видны посетителю в открытом виде. Объект создают так же, как [Cookie](../cookie/index.md), и передают в `HttpResponse::addCookie`.

Значение шифрует ядро при отправке ответа: `HttpResponse` вызывает [CookiesCrypter](../cookies-crypter/index.md) и отправляет части, которые тот собрал. При чтении запроса `HttpRequest` тем же классом расшифровывает значение обратно.

Значение в браузере не читается: в cookie лежит зашифрованная строка. Длинное значение ядро делит на несколько частей, потому что одна cookie ограничена по размеру.

Шифрование и деление на части описаны в статье [Защищенные cookie](../../../../security/secure-cookies.md).

{% note warning "" %}

Значение шифрованной cookie ядро отправляет частями, а части собирает `CookiesCrypter`. Режим `SameSite`, заданный через `setSameSite`, в шифрованную cookie не попадает: [copyAttributesTo](copy-attributes-to.md) его не переносит. Части получают `SameSite` из ключа `samesite` секции `cookies` в `.settings.php`.

{% endnote %}

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [copyAttributesTo](copy-attributes-to.md) | Переносит домен, срок, флаги и путь в другую cookie | |

## Наследование {#inheritance}

Класс наследует [Cookie](../cookie/index.md) и вместе с ним `Bitrix\Main\Web\Http\Cookie`.

### Унаследованные методы {#inherited-methods}

Методы `getName`, `setName`, `getValue`, `setValue`, `getExpires`, `setExpires`, `getDomain`, `setDomain`, `getPath`, `setPath`, `getSecure`, `setSecure`, `getHttpOnly`, `setHttpOnly`, `getSameSite`, `setSameSite`, `getOriginalName`, `setSpread` и `getSpread` работают как в классе [Cookie](../cookie/index.md).

Не меняйте имя шифрованной cookie через `setName` и передавайте в конструктор имя без префикса. Список частей строится по исходному имени, а сами части называются по текущему: если имена расходятся, ядро не расшифрует cookie.

## Смотрите также

- [Защищенные cookie](../../../../security/secure-cookies.md)
- [CookiesCrypter](../cookies-crypter/index.md)
- [Cookie-файлы](../../../../framework/cookies.md)
