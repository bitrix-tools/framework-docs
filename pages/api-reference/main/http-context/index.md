---
title: HttpContext — контекст HTTP-запроса
description: Класс Bitrix\Main\HttpContext расширяет контекст методами смены адреса запроса и выбора сайта, языка и региональных настроек.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `HttpContext` — контекст запроса, который создает [HttpApplication](../http-application/index.md). Метод [Context::getCurrent](../context/get-current.md) возвращает объект этого класса в HTTP-запросе и при запуске скрипта из консоли с подключением ядра.

Класс добавляет к методам [Context](../context/index.md):

- методы [rewriteUri](rewrite-uri.md) и [transferUri](transfer-uri.md) — меняют адрес запроса и добавляют параметры из строки в запрос и данные сервера,
- метод [initializeCulture](initialize-culture.md) — выбирает сайт, язык и региональные настройки.

Ядро само вызывает метод `initializeCulture`, когда подключает `prolog_before.php`. В коде приложения методы класса нужны редко — например, чтобы собрать отдельный контекст для теста или обработчика адресов.

Подробнее — в разделе «Контекст» статьи [Приложение и контекст](../../../framework/app-and-context.md).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает контекст для HTTP-приложения | |
| [rewriteUri](rewrite-uri.md) | Заменяет адрес запроса и добавляет параметры из строки в запрос | |
| [transferUri](transfer-uri.md) | Передает запрос другому файлу и добавляет параметры из строки в запрос | |
| [initializeCulture](initialize-culture.md) | Выбирает сайт, язык и региональные настройки | |

## Константы класса {#constants}

| Константа | Значение | Описание |
| --- | --- | --- |
| `CACHE_TTL` | `86400` | Задает время кеширования в секундах для запросов сайта, языка и региональных настроек в методе [initializeCulture](initialize-culture.md) |

## Наследование {#inheritance}

Класс наследует [Context](../context/index.md).

### Унаследованные методы {#inherited-methods}

Методы чтения и замены запроса, ответа, сервера, сайта, языка и региональных настроек работают как в классе [Context](../context/index.md). Конструктор класса принимает только `HttpApplication` — подробнее на странице [__construct](construct.md).

## Примеры

**Пример.** Код проверяет, что контекст текущего запроса — объект `HttpContext`, и выводит идентификатор языка:

```php
<?php
use Bitrix\Main\Context;
use Bitrix\Main\HttpContext;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = Context::getCurrent();

echo ($context instanceof HttpContext ? 'HttpContext' : 'Context') . PHP_EOL;
echo $context->getLanguage();
```

Код выведет `HttpContext` и идентификатор языка, например `ru`.

## Смотрите также

- [Context](../context/index.md)
- [HttpApplication](../http-application/index.md)
- [HttpRequest](../http-request/index.md)
- [Server](../server/index.md)
- [Приложение и контекст](../../../framework/app-and-context.md)
