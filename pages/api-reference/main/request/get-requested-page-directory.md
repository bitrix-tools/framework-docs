---
title: Получить каталог запрошенной страницы Request::getRequestedPageDirectory
description: Метод Request::getRequestedPageDirectory возвращает каталог запрошенной страницы с косой чертой в конце.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Request::getRequestedPageDirectory` возвращает каталог запрошенной страницы с косой чертой в конце, например `/catalog/`. Источник каталога — путь, который возвращает [getRequestedPage](get-requested-page.md).

Сигнатура метода в классе `Bitrix\Main\Request`:

```php
public function getRequestedPageDirectory()
```

## Возвращаемое значение

Метод возвращает строку с каталогом страницы и `/` в конце. Для страницы в корне сайта и для запроса без страницы метод возвращает `/`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\IO\InvalidPathException` | Путь запрошенной страницы содержит нулевой байт или `..` поднимается выше начала пути. Метод `getRequestedPage` берет путь из `SCRIPT_NAME`, у `HttpRequest` — из адреса `REQUEST_URI`, и выбрасывает исключение |

## Особенности

- Метод запоминает результат в объекте запроса. Повторный вызов возвращает сохраненное значение.
- Каталог зависит от метода `getRequestedPage` объекта. У [HttpRequest](../http-request/index.md) этот метод берет путь из адреса запроса `REQUEST_URI`.

## Примеры

**Пример 1.** Код выводит каталог запрошенной страницы текущего запроса:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = Context::getCurrent()->getRequest();

echo $request->getRequestedPageDirectory();
```

Для адреса `/catalog/units/index.php` код выведет `/catalog/units/`. При запуске из консоли результат зависит от пути к скрипту, который передали интерпретатору PHP.

**Пример 2.** Код создает два запроса с данными сервера без `REQUEST_URI` и выводит каталоги страниц:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (['/catalog/units/index.php', '/index.php'] as $scriptName)
{
    $request = new HttpRequest(new Server(['SCRIPT_NAME' => $scriptName]), [], [], [], []);
    echo $request->getRequestedPageDirectory() . PHP_EOL;
}
```

Код выведет `/catalog/units/` и `/`.

## Смотрите также

- [Request::getRequestedPage](get-requested-page.md)
- [Request::isAdminSection](is-admin-section.md)
