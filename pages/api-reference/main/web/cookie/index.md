---
title: Cookie — cookie ответа сайта
description: Класс Bitrix\Main\Web\Cookie описывает cookie, которую сайт отправляет посетителю через HttpResponse::addCookie. Добавляет префикс к имени, берет домен из настроек сайтов и управляет передачей cookie на другие сайты.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Cookie` нужен, чтобы установить cookie посетителю сайта. Создайте объект, задайте параметры и передайте его в [HttpResponse::addCookie](../../http-response/add-cookie.md). Ядро отправит cookie вместе с заголовками ответа.

От родительского класса `Bitrix\Main\Web\Http\Cookie` класс отличается настройками сайта. Конструктор добавляет к имени префикс, по умолчанию `BITRIX_SM_`, срок действия по умолчанию — 360 дней, флаги `Secure`, `HttpOnly` и `SameSite` берутся из секции `cookies` конфигурации ядра. Домен по умолчанию берется из списка доменов сайтов.

Объекты `Http\Cookie` использует HTTP-клиент: их хранит коллекция [HttpCookies](../http-cookies/index.md). Для шифрованных значений есть наследник `Bitrix\Main\Web\CryptoCookie`.

Подробнее о работе с cookie — в статье [Cookie-файлы](../../../../framework/cookies.md).

## Константы

Константы — флаги режима передачи cookie для метода [setSpread](set-spread.md). Флаги объединяются побитовым «или».

| Константа | Значение | Описание |
| --- | --- | --- |
| `SPREAD_SITES` | `1` | Передает cookie на домены других сайтов через `/bitrix/spread.php` |
| `SPREAD_DOMAIN` | `2` | Отправляет cookie в заголовке ответа текущего домена |

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getOriginalName](get-original-name.md) | Возвращает имя cookie без префикса, как его передали в конструктор | |
| [setSpread](set-spread.md) | Задает режим передачи cookie: на текущий домен, на другие сайты или оба | |
| [getSpread](get-spread.md) | Возвращает режим передачи cookie | |
| [getCookieDomain](get-cookie-domain.md) | Возвращает домен из списка доменов сайтов, который подходит текущему хосту | |
| [normalizeName](normalize-name.md) | Удаляет из имени cookie недопустимые символы | |

## Наследование

Класс наследует `Bitrix\Main\Web\Http\Cookie`.

### Реализация методов базового класса {#implemented-methods}

| Метод | Особенность реализации |
| --- | --- |
| `__construct($name, $value, $expires = null, $addPrefix = true)` | Параметры без объявленных типов. Четвертый параметр `$addPrefix` добавляет к имени префикс из опции `cookie_name` главного модуля, по умолчанию `BITRIX_SM_`. Если имя уже начинается с префикса, префикс не повторяется. Если `$expires` равен `null`, срок действия — текущее время плюс 31 104 000 секунд, 360 дней. У родителя по умолчанию `0`. Режим передачи по умолчанию объединяет флаги `SPREAD_DOMAIN` и `SPREAD_SITES`. Флаги `Secure`, `HttpOnly` и `SameSite` берутся из секции `cookies` конфигурации ядра, файл `/bitrix/.settings.php`, ключи `secure`, `http_only` и `samesite`. Без настроек `Secure` — `false`, `HttpOnly` — `true` |
| `getDomain` | Если домен не задан через `setDomain`, вызывает [getCookieDomain](get-cookie-domain.md) и запоминает результат в объекте. Когда подходящего домена нет, возвращает пустую строку, а не `null` |

### Унаследованные методы {#inherited-methods}

Методы `setName`, `getName`, `setValue`, `getValue`, `setExpires`, `getExpires`, `setDomain`, `setPath`, `getPath`, `setSecure`, `getSecure`, `setHttpOnly`, `getHttpOnly`, `setSameSite` и `getSameSite` работают как в классе `Bitrix\Main\Web\Http\Cookie`. Метод `setName` заменяет имя целиком и префикс не добавляет. Константы `SAME_SITE_NONE`, `SAME_SITE_LAX` и `SAME_SITE_STRICT` для `setSameSite` объявлены в родителе.

## Смотрите также

- [Cookie-файлы](../../../../framework/cookies.md)
- [HttpResponse::addCookie](../../http-response/add-cookie.md)
- [HttpCookies](../http-cookies/index.md)
