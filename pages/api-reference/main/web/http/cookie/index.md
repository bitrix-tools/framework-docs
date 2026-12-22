---
title: Cookie — cookie HTTP-клиента
description: Класс Bitrix\Main\Web\Http\Cookie описывает cookie, которую HTTP-клиент отправляет на другой сайт. Хранит имя, значение, домен, срок и флаги Secure, HttpOnly, SameSite.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\Http`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Cookie` описывает cookie, которую HTTP-клиент отправляет на другой сайт. Объект создают, когда cookie для запроса задают вручную, и передают в `HttpClient::setCookies` или через опцию `cookies` конструктора клиента.

Коллекция [HttpCookies](../../http-cookies/index.md) хранит объекты этого класса. Метод `HttpCookies::addFromString` создает cookie из значения заголовка `Set-Cookie` и сохраняет только имя и значение. Метод `HttpCookies::implode` собирает из объектов заголовок `Cookie`.

На запрос HTTP-клиента влияют только имя и значение. Домен, путь, срок и флаги клиент не отправляет, их использует наследник `Cookie` в ответе сайта.

Cookie посетителю сайта ставит не этот класс, а наследник [Cookie](../../cookie/index.md). Он добавляет к имени префикс, берет флаги из настроек ядра, задает срок 360 дней по умолчанию и переопределяет `getDomain`.

Класс не проверяет значения. Домен, путь и `SameSite` записываются в объект как переданы.

## Константы

Константы — допустимые значения для метода [setSameSite](set-same-site.md).

| Константа | Значение | Описание |
| --- | --- | --- |
| `SAME_SITE_NONE` | `None` | Браузер отправляет cookie вместе с запросами с других сайтов |
| `SAME_SITE_LAX` | `Lax` | Браузер отправляет cookie при переходе по ссылке на сайт и не отправляет с чужих запросов |
| `SAME_SITE_STRICT` | `Strict` | Браузер отправляет cookie только с запросов своего сайта |

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает cookie с именем, значением и сроком | |
| [setDomain](set-domain.md) | Задает домен cookie | |
| [getDomain](get-domain.md) | Возвращает домен cookie | |
| [setExpires](set-expires.md) | Задает срок действия cookie | |
| [getExpires](get-expires.md) | Возвращает срок действия cookie | |
| [setHttpOnly](set-http-only.md) | Задает признак `HttpOnly` | |
| [getHttpOnly](get-http-only.md) | Возвращает признак `HttpOnly` | |
| [setName](set-name.md) | Задает имя cookie | |
| [getName](get-name.md) | Возвращает имя cookie | |
| [setPath](set-path.md) | Задает путь cookie | |
| [getPath](get-path.md) | Возвращает путь cookie | |
| [setSecure](set-secure.md) | Задает признак `Secure` | |
| [getSecure](get-secure.md) | Возвращает признак `Secure` | |
| [setValue](set-value.md) | Задает значение cookie | |
| [getValue](get-value.md) | Возвращает значение cookie | |
| [setSameSite](set-same-site.md) | Задает режим `SameSite` | |
| [getSameSite](get-same-site.md) | Возвращает режим `SameSite` | |

## Наследование {#inheritance}

От класса наследуется [Cookie](../../cookie/index.md) — cookie ответа сайта. От `Cookie` наследуется [CryptoCookie](../../crypto-cookie/index.md), значение которой ядро шифрует.

| Класс | Собственные методы |
| --- | --- |
| [Cookie](../../cookie/index.md) | `getOriginalName`, `setSpread`, `getSpread`, `getCookieDomain`, `normalizeName` |
| [CryptoCookie](../../crypto-cookie/index.md) | [copyAttributesTo](../../crypto-cookie/copy-attributes-to.md) |

## Смотрите также

- [Cookie-файлы](../../../../../framework/cookies.md)
- [HttpCookies](../../http-cookies/index.md)
- [Cookie — cookie ответа сайта](../../cookie/index.md)
